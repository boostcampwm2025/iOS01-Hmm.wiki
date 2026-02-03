# Actor to MainActor Migration 검증 및 구조 개선

## Situation (상황)

<img height="500" alt="image" src="https://github.com/user-attachments/assets/c90d7065-4b37-4804-82b7-c779b6bb80ee" />

게임 내에는 사용자의 입력으로 골드가 증가하는 **탭 게임**과, 1초마다 자동으로 골드가 증가하는 **Auto-Gold 시스템**이 함께 존재합니다.

이 두 로직은 동시에 Wallet의 골드 값에 접근하여 값을 변경하게 되며, 이론적으로는 **Data Race가 발생**하여
골드 계산이 누락되거나 의도하지 않은 값이 저장될 가능성이 있다고 판단했습니다.

이를 해결하기 위해 `User`를 `actor`로 정의하고, 유저의 상태를 actor 내부에서 관리하는 구조를 도입했습니다.

하지만 **actor에 대한 충분한 이해 없이** 구조를 설계한 결과, actor 내부에 class reference가 그대로 포함되고 외부로 노출되는
다음과 같은 형태의 구조가 만들어졌습니다.

```
┌─────────────────────────────────────┐
│  actor User                         │  <- Actor 격리 경계
│  ┌────────────────────────────────┐ │
│  │ let wallet: Wallet (class)     │ │  ⚠️ Reference 유출
│  │   ├─ var gold: Int             │─┼──> 외부에서 직접 수정 가능
│  │   └─ var diamond: Int          │ │
│  │                                 │ │
│  │ let inventory: Inventory(class)│ │  ⚠️ Reference 유출
│  │   ├─ equipmentItems            │─┼──> 내부 요소도 class
│  │   └─ consumableItems           │ │
│  │                                 │ │
│  │ let record: Record (class)     │ │  ⚠️ Reference 유출
│  │   └─ 다수의 상태 프로퍼티      │ │
│  └────────────────────────────────┘ │
└─────────────────────────────────────┘

// 외부 코드: user.wallet.addGold(100)
```

형태상으로는 actor를 사용하고 있었지만, 실제로는 **actor 격리가 거의 의미 없는 구조**였습니다.

이 구조가 실제로 동시성 문제를 발생시키는지 확인하기 위해, 상황을 검증하는 테스트 코드를 작성하게 되었습니다.

## Task (과제)

이번 작업에서 해결해야 할 과제는 다음과 같았습니다.

- **현재 actor 구조가 실제로 동시성 안전성을 제공하고 있는지 검증**할 것
- 테스트 결과가 항상 성공한다면, 그 이유가 **구조적인 안전성인지, 우연한 실행 환경 때문인지** 구분할 것
- 검증 결과를 바탕으로 **이 프로젝트에 적합한 동시성 모델을 다시 정의**할 것

단순히 구조를 수정하는 것이 아니라, **왜 이 문제가 발생하지 않고 있는가**를 이해하는 것이 이번 작업의 핵심 과제였습니다.

## Action (행동)

### 1. 동시성 문제 검증을 위한 테스트 코드 작성

먼저, 탭 입력과 자동 골드 증가가 동시에 발생하는 상황을 가정하여 동시성 테스트 코드를 작성했습니다.

```swift
@Test("User Wallet - 동시 gold 추가 시 데이터 무결성 검증")
func walletGoldConcurrentAddition() async throws {
    let user = await User(nickname: "TestUser")
    let iterations = 100_000

    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<iterations {
            group.addTask {
                await user.wallet.addGold(1)
            }
        }
    }

    let finalGold = await user.wallet.gold
    #expect(finalGold == iterations)
}
```

하지만 테스트는 **여러 번 반복 실행해도 항상 성공**했고, 예상했던 race condition은 재현되지 않았습니다.
이 결과로 인해 현재 구조가 실제로 안전한 것인지에 대한 의문이 생겼습니다.

### 2. 테스트 결과 분석 및 원인 조사

테스트가 실패하지 않는 이유를 파악하기 위해 프로젝트 설정과 실행 환경을 조사했습니다.

그 과정에서 **`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`** 설정이 활성화되어 있음을 확인했고,
명시적인 actor isolation이 없는 대부분의 코드가 **컴파일러에 의해 자동으로 `@MainActor`로 격리**되고 있음을 알게 되었습니다.

그 결과, 현재 프로젝트에서는

- actor 구조가 올바르게 설계되어서가 **아니라**
- **MainActor 기반의 단일 실행 컨텍스트** 덕분에 상태 변경이 직렬로 처리되고 있었고,
- 이로 인해 Data Race가 **우연히 발생하지 않는 상태**였습니다.

해당 분석과 테스트 과정에 대한 상세한 내용은 아래 문서에 별도로 정리했습니다.

👉 [Swift Concurrency Race Condition 분석](https://github.com/boostcampwm2025/iOS01-Hmm/wiki/Swift-Concurrency-Race-Condition-%EB%B6%84%EC%84%9D)

### 3. 프로파일링 계획과 재검토

초기에는 actor 구조를 제거하고 전체 상태를 `@MainActor` 기반의 class 구조로 변경한 뒤,
변경 전후의 **메인 스레드 점유율**을 프로파일링하여 성능 차이를 확인할 계획이었습니다.

실제로 Instruments를 통해 작업 전 상태를 확인해본 결과, 예상대로 User 관련 로직이 메인 스레드에서 동작하고 있었습니다.
그런데 메인 스레드 점유율 자체는 **그렇게 높아 보이지 않았습니다**.

이는 조사 결과와 일치했습니다:

- **이미 현재 코드 대부분이 MainActor에서 실행**되고 있었고
- `actor` → `@MainActor class` 구조로 변경하더라도 **실행 컨텍스트 자체에는 큰 차이가 발생하지 않으며**
- 점유율도 문제가 될 정도가 아니었기 때문에, 프로파일링을 통해 **의미 있는 성능 개선 수치를 얻기 어렵다**고 판단했습니다.

결과적으로 단순한 구조 변경과 성능 측정은 **문제의 본질을 검증하기보다는 형태만 바꾸는 작업**이 될 가능성이 높다고 판단했습니다.

### 4. 설계 방향 결정

위의 과정을 통해 이번 문제의 핵심은
**성능이나 메인 스레드 점유율을 최적화하는 것이 아니라**,

- 현재 안전해 보이는 동작이 **구조적으로 보장된 결과인지**
- 아니면 **특정 컴파일 설정과 실행 환경에 의해 우연히 유지**되고 있는 상태인지

를 명확히 구분하는 데 있음을 인지하게 되었습니다.

현재 프로젝트에서는 **Default Actor Isolation** 설정으로 인해 의도와 무관하게 많은 코드가 MainActor에서 실행되고 있었고,
그 결과 Data Race가 발생하지 않는 상태가 유지되고 있었습니다.

그러나 이는 **actor 구조가 올바르게 설계된 결과**라기보다는,
**불완전한 구조가 우연히 안전해 보이고 있는 상황**에 가까웠습니다.

이에 따라 이번 설계에서는 다음과 같은 방향을 선택했습니다.

#### 변경 방향

1. **User를 `actor`에서 일반 `class`로 변경**
   - 전체 상태의 소유자이자 진입점 역할만 수행
   - actor isolation의 오해를 방지

2. **UI 바인딩 타입에 `@MainActor` 명시**
   - `Wallet`, `Inventory`, `Record` 등
   - 실행 컨텍스트를 명확히 제한

3. **복잡한 비즈니스 로직은 별도 계층에서 처리**
   - 기존과 같이 책임 분리 유지

이러한 구조를 통해 **동시성 안전성을 "우연히 얻는 속성"이 아니라**
**코드 상에서 명확히 드러나는 설계 제약**으로 만들고자 했습니다.

### 5. 실제 구조 변경 및 검증

설계 방향을 결정한 후, 실제로 코드를 변경하고 Instruments와 테스트를 통해 검증했습니다.

먼저 `User`를 `actor`에서 `@MainActor class`로 변경하고, 하위 타입인 `Wallet`, `Inventory`, `Record`에도 `@MainActor`를 명시적으로 적용했습니다.

```swift
// User.swift
@MainActor
final class User {
    let wallet: Wallet
    let inventory: Inventory
    let record: Record
    // ...
}
```

변경 후 **Instruments의 Time Profiler**로 실행 컨텍스트를 확인했습니다.

<img width="1130" height="675" alt="image" src="https://github.com/user-attachments/assets/027e785d-2638-4d51-97e6-cd6881571e32" />

전체 스레드를 나열한 후 "User"로 필터링하여 검색한 결과:

<img width="1130" height="675" alt="image" src="https://github.com/user-attachments/assets/1ac11ece-dd99-4bcd-a531-e28f12a85dc1" />

변경 전에도 메인 스레드에서만 실행되었고,

<img width="1130" height="675" alt="image" src="https://github.com/user-attachments/assets/0cb5e371-fb51-4dd4-9ac8-e1e7f19af0d5" />

변경 후에도 동일하게 메인 스레드에서만 실행되는 것을 확인했습니다.

이어서 동시성 테스트를 재실행했습니다. 100,000번의 동시 골드 추가 연산을 수행하는 테스트는 변경 후에도 여전히 성공했습니다. MainActor에서 순차 실행되므로 race condition이 발생하지 않았습니다.

참고로, GCD를 직접 사용하여 MainActor 보호를 우회하는 테스트는 의도적으로 실패했습니다. 이는 **Swift Concurrency를 우회하면 안전하지 않다**는 것을 보여주지만, 실제 프로덕션 코드에서는 GCD를 직접 사용하지 않으므로 해당 테스트는 제거했습니다.

## Result (결과)

Instruments 검증과 테스트를 통해 확인한 결과, 변경 전후의 실행 컨텍스트는 동일했습니다. 모두 MainActor에서 순차 실행되고 있었고, race condition도 발생하지 않았습니다.

하지만 실행 결과가 동일하다고 해서 두 구조가 같은 것은 아닙니다.

**변경 전 `actor User` 구조**는 Default Actor Isolation 설정 덕분에 **우연히 안전**했습니다. actor 내부에 class reference가 노출되어 있어 격리가 불완전했지만, 컴파일러가 자동으로 MainActor를 적용해주면서 문제가 드러나지 않았습니다.

**변경 후 `@MainActor class User` 구조**는 **의도적으로 안전**합니다. 코드에 `@MainActor`를 명시함으로써, 컴파일러 설정과 무관하게 동시성 모델이 명확히 드러납니다.

```
┌─────────────────────────────────────┐
│  @MainActor class User              │  <- 명시적 MainActor 격리
│  ┌────────────────────────────────┐ │
│  │ let wallet: Wallet             │ │  @MainActor class
│  │ let inventory: Inventory       │ │  @MainActor class
│  │ let record: Record             │ │  @MainActor class
│  └────────────────────────────────┘ │
└─────────────────────────────────────┘

모든 상태 변경 → MainActor에서 순차 실행 → Data Race 구조적으로 방지
```

동일한 안전성을 제공하지만, 후자가 더 나은 이유는 다음과 같습니다.

첫째, **컴파일러 설정에 의존하지 않습니다**. Default Actor Isolation이 비활성화되어도 안전성이 유지되며, 팀원 누구나 코드만 보고 동시성 모델을 파악할 수 있습니다.

둘째, **actor 격리의 한계를 명확히 인지했습니다**. actor 내부의 class reference는 격리되지 않는다는 것을 이해하고, 불완전한 격리보다는 명시적인 MainActor를 선택했습니다.

셋째, **테스트 성공의 이유를 이해하는 것이 중요함**을 확인했습니다. 테스트가 통과한다고 해서 구조가 올바른 것은 아니며, "왜 성공하는가"를 이해해야 진짜 안전성을 보장할 수 있습니다.

이번 작업을 통해 **동시성 안전성을 "우연히 얻는 속성"에서 "코드 상에서 명확히 드러나는 설계 제약"으로** 전환할 수 있었습니다.
