## **Situation (상황)**
<img width="200"  alt="스크린샷, 2026-02-05 오전 2 19 02" src="https://github.com/user-attachments/assets/f33c9647-27d1-4833-bbb3-c691746192a5" />

"데이터 쌓기" 게임 화면의 실제 렌더링과 프레임 단위 로직이 집중되어 있는 **SpriteKit 기반의 `StackGameScene` 내부에서
불필요하게 메인 스레드가 사용되는 지점을 찾아 개선하기 위해**, `StackGameScene` 파일에 대한 성능 분석을 진행하였습니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/bd9f02fc-0f93-49a8-b49e-4b16bd9e3a13" />

`StackGameScene`을 대상으로 **Instruments – Time Profiler**로 콜 트리를 확인한 결과,

블록이 낙하하는 구간 동안 **`evaluateBlock` 함수의 실행이** `DispatchQueue.main.asyncAfter`를 통해 메인 큐에 예약되는 패턴을 확인하였습니다.

블록을 생성하고 좌우로 움직이는 `spawnBlock` 함수의 로직도 동일한 방식으로 메인 큐에 예약되는 것을 확인했습니다.

이러한 구조는 SpriteKit의 프레임 루프와 분리된 방식으로 동작하고 있어, Scene의 일시정지나 종료 시점과 무관하게 로직이 실행되는 문제를 야기하며, 불필요한 스케줄링 비용 또한 발생하므로 개선의 여지가 있다고 판단했습니다.

---

## **Task (과제)**

1. `DispatchQueue.main.asyncAfter` 기반의 작업 예약 구조를 제거하여 블록 낙하 판정 및 블록 생성 로직을 SpriteKit 프레임 루프에 통합시킨다.

---

## **Action (해결)**

현재 코드에서 **DispatchQueue**를 사용하여 실행되는 작업은 크게 두 가지입니다.

- `evaluateBlock`: 떨어지기 시작한 블록이 목표 지점에 닿을 때까지 반복적으로 호출되며 목표 지점 도달 여부를 확인합니다. 

   이때 지속적인 메인 큐 스케줄링 비용이 발생할 수 있습니다.  

```swift
    private func evaluateBlock() {
        guard
            let block = currentBlockView,
            let previousBlock = stackGame.previousBlock,
            !isPaused
        else { return }

        // StackGame의 previousBlock 정보를 사용해 목표 Y 계산
        let targetY = previousBlock.positionY + previousBlock.height

        if block.position.y <= targetY {
            // 목표 위치에 도달했으므로 정렬 체크
            // 정렬 성공/실패에 따라 물리 처리를 다르게 적용
            checkAlignmentAndHandle(targetY: targetY)
        } else {
            // 아직 도달하지 않았으면 0.05초 뒤에 재확인
            DispatchQueue.main.asyncAfter(deadline: .now() +  Constant.Time.evaluationCheckInterval) { [weak self] in
                self?.evaluateBlock()
            }
        }
    }
```

- `spawnBlock`: 좌우로 이동하는 새 블록을 생성하고 이동시킵니다.

```swift
    func placeBlockFail() {
        guard
            let block = currentBlockView,
            let currentBlock = stackGame.currentBlock
        else { return }

        // 폭탄 블록 실패 = 보상, 일반 블록 실패 = 패널티
				// ....
        // 일정 시간 후 블록 제거 및 다음 블록 생성
        DispatchQueue.main.asyncAfter(deadline: .now() + Constant.Time.failedBlockRemovalDelay) { [weak self] in
            block.removeFromParent()
            self?.spawnBlock()
        }
        currentBlockView = nil
    }
```

두 작업은 **실행 시점과 트리거 조건이 서로 다르기 때문에**, 두 작업을 각각 SpriteKit 프레임 루프로 통합하는 방법 또한 상이하였습니다. 

먼저 `evaluateBlock` 로직의 경우, 

기존 코드에서 의도적으로 0.05초라는 간격을 설정하여 메인 큐에 작업을 예약했지만, SpriteKit의 프레임 사이클에 통합시킨다면 자동으로 프레임 단위 업데이트가 가능합니다.

이를 SpriteKit이 제공하는 프레임 기반 콜백인 `didSimulatePhysics()`내부에서 실행되도록 하여,

낙하 판정이 엔진의 업데이트 루프 내부에서 수행되도록 구조를 변경하였습니다.


참고로 SpriteKit의 프레임 사이클은 아래와 같습니다.

<img width="700"  alt="image" src="https://github.com/user-attachments/assets/282c0a9f-e9f4-4f93-a794-b6f2c3e2d17e" />


### 사이클 내에서 위치 판정은 언제? 해야할까

현재 블록 낙하는 SpriteKit 물리 엔진에 의해 처리되고 있으므로, 좌표 판정 시점은 물리 계산 이후가 적절하다고 판단했습니다. 이에 따라,

- 물리 연산 이전 시점에 호출되는 `update(_:)` 대신
- 물리 연산 이후 시점에 호출되는 `didSimulatePhysics()`

를 사용했습니다.

해당 메서드는 프레임마다 실행됩니다. 그러나 실제 블록 정렬을 체크하고 처리하는 로직은 한 번만 실행되어 부하가 거의 없다고 볼 수 있습니다.

```swift
    /// 매 프레임마다 실행되며, 물리 계산이 끝난 이후 블록의 위치를 판단합니다.
    override func didSimulatePhysics() {
        guard !isGamePaused else { return }

        guard let block = currentBlockView,
              let previousBlock = stackGame.previousBlock else { return }

        // 목표 지점 Y 높이 계산
        let targetY = previousBlock.positionY + previousBlock.height

        // 3. 목표 높이 도달 체크
        if block.position.y <= targetY {
            checkAlignmentAndHandle(targetY: targetY)
        }
    }
```
---

`spawnBlock`의 경우, 이전 블록의 성공/실패 처리가 끝난 이후, 조금의 딜레이 이후에 좌우로 움직이는 새 블록을 생성하기 위해 DispatchQueue에 예약 실행되어 호출되었습니다.

이를 SpriteKit 루프에 통합하려면, `SKAction의 run + wait`을 사용할 수 있습니다.

### SKAction의 개념

AI는 `SKAction`을 **SKNode가 수행할 동작에 대한 계획**이라고 설명합니다.

Scene(장면) 위에 존재하는 Node들은 이동, 회전, 크기 변경 등 다양한 동작을 수행할 수 있으며, **각 Node는 자신에게 등록된 SKAction의 상태를 가지고 있게 됩니다.**

```swift
let moveUp = SKAction.moveBy(x: 0, y: 100, duration: 1.0)
let wait = SKAction.wait(forDuration: 0.5)
let sequence = SKAction.sequence([wait, moveUp])
node.run(sequence)
```

위 코드에서는 SKAction을 통해 노드에 `“0.5초 대기 → 1초 동안 위로 이동”`이라는 동작을 등록합니다.

- 이때 SKNode는 **액션의 진행 상태(progress)를 내부적으로 관리**합니다.
- SpriteKit 엔진은 프레임마다 실행되는 **Frame Cycle의 “Evaluate Actions” 단계**에서 각 노드의 액션 상태를 평가하고, 위치·회전·스케일 등의 변화를 실제로 적용합니다.
- 액션이 완료되면 연결된 클로저가 실행되거나 다음 액션으로 넘어갑니다. 따라서 모든 과정이 **SpriteKit의 프레임 루프 안에서 자연스럽게 동기화**됩니다.

<aside>
💡

**쉽게 이해하는 비유**

- SKAction = 노드가 “이 동작을 할 거야”라고 예약해 놓은 **체크리스트**
- 매 프레임마다 “이 단계까지 진행했는가?” 확인 → **프레임 루프에 자연스럽게 통합**
- 완료되면 다음 단계 실행(클로저, 다음 액션 등)
</aside>

따라서 기존의 DispatchQueue를 사용해 `잠시 대기 후 → spawnBlock 실행` 구조를, SKAction을 기반으로 변경하게 되었습니다.

**변경 전**

```swift
DispatchQueue.main.asyncAfter(deadline: .now() + Constant.Time.bombRemovalDelay) { [weak self] in
		block.removeFromParent()
	  self?.spawnBlock()
}
```

**변경 후**

```swift
runAfterDelay(on: block, delay: Constant.Time.bombRemovalDelay) { [weak self] in
    block.removeFromParent()
    self?.spawnBlock()
}

// runAfterDelay 헬퍼 메서드 추가 - 일정 딜레이 이후 후속 작업 실행
func runAfterDelay(on block: SKNode, delay: TimeInterval, completion: @escaping () -> Void) {
    let action = SKAction.sequence([
         SKAction.wait(forDuration: delay),
         SKAction.run(completion)
     ])
     block.run(action)
 }
```

---

## **Result (결과)**

1. **DispatchQueue 기반 반복 예약 제거**
    - 기존 `evaluateBlock`과 `spawnBlock`의 반복 `DispatchQueue.main.asyncAfter` 호출이 제거되었습니다.
    - 매 실행시 메인 큐에 작업을 예약하는 스케줄링 비용이 발생하지 않습니다.
    - Scene과 독립적으로 예약된 작업이 실행될 일이 없어 불필요한 렌더링을 발생시키지 않습니다.
2. **블록 낙하 판정 로직을 SpriteKit 프레임 루프에 통합**
    - `didSimulatePhysics()`를 활용하여 블록 낙하 위치 판정이 물리 계산 이후 단계에서 보다 정확히 수행되도록 변경되었습니다.
    - 0.05초라는 임의의 간격을 사용하지 않고, 프레임 주기마다 업데이트하여 반응성과 정확도를 향상시켰습니다.
3. **SKAction 기반 블록 생성/삭제 딜레이 처리**
    - 기존 DispatchQueue로 처리하던 “잠시 대기 후 블록 제거 → 다음 블록 생성” 로직을 SKAction `wait + run` 구조로 대체하여, **SpriteKit 프레임 루프 내에서 자연스럽게 동작**하도록 개선했습니다.
    - Scene 일시정지 또는 종료 시점과 동기화되어, 블록이 제거되면 액션도 자동 정리되므로 별도의 취소 로직이 필요하지 않습니다.
4. **개선 결과 검증**
    - **측정 항목**  
      - DispatchQueue.main.asyncAfter 기반 메인 큐 작업 예약 경로 존재 여부

    - **측정 목표**  
      - 블록 낙하 판정 및 후속 처리 로직이 더 이상 메인 큐에 예약되지 않음을 확인

    - **측정 방법** 
      - 개선 전/후 코드를 각각 실행하여, 블록을 낙하하는 행위를 20번 반복 후 종료.
      - 실기기(iphone 14, 26.2) 연결 → Profile 모드에서 Instruments Time Profiler 실행 → Call Tree에서 `dispatch_after` 검색

    - **측정 결과**
      - 개선 전 Time Profiler의 Call Tree를 확인한 결과, `dispatch_after` 함수가 메인 스레드에서 실행되는 경로를 확인할 수 있었습니다.
      - 개선 후 동일 구간을 측정했을 때, `dispatch_after` 호출 경로가 관측되지 않았습니다.

    |개선 전|개선 후|
    |-----|------|
    |<img height="300" alt="image" src="https://github.com/user-attachments/assets/6736778d-d6d4-4cd6-b077-679fcd88ad1c"/>|<img height="300" alt="image" src="https://github.com/user-attachments/assets/8c0c3d3d-bd53-4b93-9ac9-d29b311f958c" />|



  - 이번 개선을 통해 블록 낙하 완료 판단 로직을 DispatchQueue 기반 재귀 폴링 구조에서 SpriteKit의 `didSimulatePhysics` 라이프사이클 기반 처리로 전환하였으며,  
  그 결과 메인 큐에 반복적으로 예약되던 지연 호출을 제거할 수 있었습니다.

