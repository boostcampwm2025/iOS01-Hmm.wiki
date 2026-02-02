## Situation (상황)

게임 내 재화 시스템을 구현하면서 **동시성 안전성을 검증하기 위한 테스트**를 작성했습니다.

게임에서는 여러 이벤트가 동시에 발생하며 골드가 증가할 수 있기 때문에,
**race condition이 발생하지 않는지 확인**하는 것이 중요했습니다.

테스트 코드에서는 `User` actor와 일반 클래스인 `Wallet`을 사용했습니다.

```swift
actor User {
    let wallet: Wallet
}

final class Wallet {
    private(set) var gold: Int = 0

    func addGold(_ amount: Int) {
        guard amount > 0 else { return }
        gold += amount
    }
}
```

100,000번의 동시 골드 추가 연산을 수행하는 테스트를 작성했습니다.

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

**race condition이 발생하여 테스트가 실패할 것으로 예상**했지만,
놀랍게도 **100,000번 반복해도 테스트가 항상 성공**했습니다.

## Task (과제)

1. 왜 동시성 보호 없이도 **테스트가 성공하는지 원인을 파악**해야 했습니다.
3. **실제 race condition을 재현**하여 진짜 문제를 검증해야 했습니다.

## Action (행동)

### 1. 원인 조사

먼저 프로젝트 설정을 확인했습니다.
Build Settings에서 다음 설정이 활성화되어 있는 것을 발견했습니다.

```
SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor
```

이는 Swift 6.2(2025년 9월 발표)부터 도입된 **Default Actor Isolation** 기능이었습니다.

#### Default Actor Isolation의 동작 원리

이 설정이 활성화되면 명시적인 actor isolation이 없는 타입에 대해
**컴파일러가 자동으로 `@MainActor`를 적용**합니다.

```swift
// 작성한 코드
final class Wallet {
    private(set) var gold: Int = 0
    func addGold(_ amount: Int) { gold += amount }
}
```

컴파일러가 실제로 처리하는 개념적 코드는 다음과 같습니다.

```swift
@MainActor   // 자동으로 추가됨
final class Wallet {
    private(set) var gold: Int = 0

    @MainActor
    func addGold(_ amount: Int) { gold += amount }
}
```

### 2. 테스트가 안전하게 동작한 이유 분석

테스트 코드의 실행 흐름을 분석했습니다.

```swift
await withTaskGroup(of: Void.self) { group in
    for _ in 0..<100_000 {
        group.addTask {
            await user.wallet.addGold(1)
        }
    }
}
```

#### 실행 흐름

1. **`user.wallet` 접근**
   - `User` actor의 `let` 프로퍼티는 nonisolated
   - `await` 없이 접근 가능

2. **`addGold(1)` 호출**
   - Default Actor Isolation으로 인해 `@MainActor` 메서드로 인식
   - 자동으로 MainActor로 hop

3. **순차 실행**
   - 모든 작업이 MainActor의 serial executor에서 실행
   - race condition 발생 불가

실제 실행 흐름은 다음과 같았습니다.

```
Task 1  → MainActor Queue
Task 2  → MainActor Queue
Task 3  → MainActor Queue
...
Task N  → MainActor Queue

MainActor (Serial Executor):
[Task 1] → [Task 2] → [Task 3] → ... → [Task N]
```

### 3. Race Condition 재현 테스트

Swift Concurrency의 보호를 **의도적으로 우회**하여
실제 race condition을 재현하는 테스트를 작성했습니다.

#### 테스트 1: DispatchQueue 사용 (진짜 멀티스레딩)

```swift
@Test("Wallet DispatchQueue Concurrent - race condition 재현")
func walletDispatchQueueRaceCondition() async throws {
    let user = await User(nickname: "test")
    let wallet = await user.wallet
    let iterations = 10_000

    await withCheckedContinuation { continuation in
        let group = DispatchGroup()

        for _ in 0..<iterations {
            group.enter()
            DispatchQueue.global(qos: .userInitiated).async {
                wallet.addGold(1)   // ⚠️ MainActor 보호 우회
                group.leave()
            }
        }

        group.notify(queue: .main) {
            continuation.resume()
        }
    }

    let finalGold = wallet.gold
    #expect(finalGold == iterations) // ❌ 실패 발생
}
```

이 테스트는 **예상대로 실패**했습니다.

#### 실패 원인

| Swift Concurrency | GCD |
|-------------------|-----|
| Cooperative | Preemptive |
| Actor isolation | Isolation 없음 |
| await 기반 hop | OS 강제 context switch |

GCD는 Swift Concurrency의 actor isolation을 우회하므로
**진짜 race condition이 발생**했습니다.

#### 테스트 2: 다중 스레드 반복 호출

더 극단적인 조건을 만들기 위해 **여러 스레드에서 동시에 반복 호출**하는 테스트를 작성했습니다.

```swift
@Test("Wallet Multiple Threads - race condition 재현")
func walletMultipleThreadsRaceCondition() async throws {
    let user = await User(nickname: "test")
    let wallet = await user.wallet
    let iterations = 10_000
    let threadCount = 10

    await withCheckedContinuation { continuation in
        let group = DispatchGroup()

        for _ in 0..<threadCount {
            group.enter()
            DispatchQueue.global().async {
                for _ in 0..<(iterations / threadCount) {
                    wallet.addGold(1)
                }
                group.leave()
            }
        }

        group.notify(queue: .main) {
            continuation.resume()
        }
    }

    let finalGold = wallet.gold
    #expect(finalGold == iterations) // ❌ 확실히 실패
}
```

이 테스트 또한 **확실하게 실패**했습니다.

## Result (결과)

Swift 6.2의 **Default Actor Isolation 기능**으로 인해
명시적인 actor 선언 없이도 자동으로 `@MainActor`가 적용되어
**우연히 동시성 안전성이 보장**되었음을 확인했습니다.

이를 통해 **동시성 이슈를 사전에 방지**할 수 있는 구조를 확립했고,
팀 전체가 **안전한 동시성 패턴**을 공유할 수 있게 되었습니다.

## 관련 링크

- [Default Actor Isolation - New Problems from Good Intentions](https://fatbobman.com/en/posts/default-actor-isolation/)
- [Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/)
