## **Situation (상황)**

"개발자 키우기" 육성 시뮬레이션 게임을 기획하면서, 4종의 미니게임(코드짜기, 언어 맞추기, 버그 피하기, 데이터 쌓기) 중 **데이터 쌓기 게임**에 블록을 떨어뜨려 쌓는 물리 기반 인터랙션이 필요했습니다.

단순히 탭하면 점수가 오르는 게임이 아니라, 블록이 좌우로 움직이다가 터치하면 중력에 의해 떨어지고, 이전 블록 위에 정확히 올라가야 성공하는 게임을 구현해야 했습니다.

처음에는 SwiftUI의 `withAnimation`과 `offset`만으로 구현을 시도했지만, 중력·충돌·물리 시뮬레이션을 직접 계산하려니 코드가 복잡해지고 자연스러운 움직임을 만들기 어려웠습니다.

또한 메인 화면에서 캐릭터가 눈을 깜빡이거나 웃는 등 간단한 애니메이션도 필요했는데, SwiftUI만으로는 프레임 기반 애니메이션을 다루기가 번거로웠습니다.

---

## **Task (과제)**

SpriteKit의 물리 엔진(SKPhysicsBody)과 액션 시스템(SKAction)을 활용해 블록 쌓기 게임을 구현하고, 이를 SwiftUI 기반 앱에 자연스럽게 통합해야 했습니다.

게임 로직(점수 계산, 성공/실패 판정)은 별도 모델로 분리하고, SpriteKit Scene은 순수하게 렌더링과 물리 처리만 담당하도록 구조를 설계하는 것이 목표였습니다.

---

## **Action (행동)**

### 1. 프로토타입으로 SpriteKit 물리 엔진 검증

본격적인 개발 전에 Prototype 프로젝트에서 SpriteKit의 물리 엔진이 블록 쌓기 게임에 적합한지 검증했습니다.

`SKPhysicsBody`로 중력과 충돌을 테스트하고, `SKAction`으로 블록 이동 애니메이션을 구현해 봤습니다.

```swift
// 물리 엔진 중력 설정
physicsWorld.gravity = CGVector(dx: 0, dy: -9.8)

// 블록에 물리 바디 적용
let physicsBody = SKPhysicsBody(rectangleOf: block.size)
physicsBody.isDynamic = true
physicsBody.mass = 1.0
physicsBody.restitution = 0.0  // 튀지 않도록
physicsBody.friction = 1.0      // 미끄러지지 않도록
block.physicsBody = physicsBody
```

### 2. BlockItem 컴포넌트 설계

블록을 `SKSpriteNode`를 상속한 `BlockItem` 클래스로 구현했습니다.

블록의 이동, 중력 활성화, 위치 고정 등 동작을 메서드로 캡슐화해서 Scene에서 간결하게 사용할 수 있도록 했습니다.

```swift
final class BlockItem: SKSpriteNode {
    private var moveAction: SKAction?
    let blockType: BlockType

    init(type: BlockType = .blue) {
        self.blockType = type
        let texture = SKTexture(imageNamed: type.imageName)
        super.init(texture: texture, color: .clear, size: type.size)
        self.anchorPoint = CGPoint(x: 0.5, y: 0)  // 하단 중앙 기준
    }

    /// 좌우 이동 시작
    func startMoving(distance: CGFloat) {
        let duration = Double.random(in: 0.5...1.0)
        let moveRight = SKAction.moveBy(x: distance, y: 0, duration: duration)
        let moveLeft = SKAction.moveBy(x: -distance, y: 0, duration: duration)
        let sequence = SKAction.sequence([moveRight, moveLeft])
        self.run(.repeatForever(sequence), withKey: "moving")
    }

    /// 이동 중지
    func stopMoving() {
        self.removeAction(forKey: "moving")
    }

    /// 중력 활성화 (터치 시 호출)
    func enableGravity() {
        self.physicsBody = SKPhysicsBody(rectangleOf: self.size)
        self.physicsBody?.isDynamic = true
        self.physicsBody?.mass = 1.0
        self.physicsBody?.restitution = 0.0
        self.physicsBody?.friction = 1.0
    }

    /// 위치 고정 (성공적으로 쌓였을 때)
    func fixPosition() {
        self.physicsBody?.isDynamic = false
        self.physicsBody?.allowsRotation = false
    }
}
```

### 3. StackGameScene과 게임 로직 분리

**게임 로직(StackGame)**과 **렌더링(StackGameScene)**을 분리했습니다.

Scene은 블록의 물리 처리와 화면 표시만 담당하고, 점수 계산·성공/실패 판정·피버 시스템은 `StackGame` 모델에서 처리합니다.

```swift
final class StackGameScene: SKScene {
    private let stackGame: StackGame  // 게임 로직 모델
    private var currentBlockView: BlockItem?
    private var blockViews: [BlockItem] = []
    
    var onBlockDropped: ((Int) -> Void)  // 결과를 SwiftUI에 전달

    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        guard currentBlockView != nil, !isProcessing else { return }
        dropBlock()
    }

    private func dropBlock() {
        guard let block = currentBlockView else { return }
        
        isProcessing = true
        block.stopMoving()      // 좌우 이동 중지
        block.enableGravity()   // 중력 활성화 → 떨어짐
        evaluateBlock()         // 정렬 체크 시작
    }
}
```

### 4. 블록 정렬 체크 및 성공/실패 분기

블록이 떨어져서 목표 높이에 도달하면, 이전 블록의 X 범위 안에 있는지 확인합니다.

정렬 성공 시 블록을 고정하고, 실패 시 물리를 유지해서 자연스럽게 떨어지도록 했습니다.

```swift
private func evaluateBlock() {
    guard let block = currentBlockView,
          let previousBlock = stackGame.previousBlock else { return }

    let targetY = previousBlock.positionY + previousBlock.height

    if block.position.y <= targetY {
        // 목표 높이 도달 → 정렬 체크
        checkAlignmentAndHandle(targetY: targetY)
    } else {
        // 아직 떨어지는 중 → 재귀적으로 체크
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.05) { [weak self] in
            self?.evaluateBlock()
        }
    }
}

private func checkAlignmentAndHandle(targetY: CGFloat) {
    guard let block = currentBlockView else { return }

    let isAligned = stackGame.checkAlignment()

    if isAligned {
        // 성공: 블록 고정
        block.fixPosition()
        block.position = CGPoint(x: block.position.x, y: targetY)
        placeBlockSuccess()
    } else {
        // 실패: 물리 유지 → 자연스럽게 떨어짐
        placeBlockFail()
    }
}
```

### 5. SKCameraNode로 카메라 자동 이동

블록이 쌓일수록 화면이 위로 올라가야 합니다.

`SKCameraNode`를 사용해서 블록 배치 성공 시 카메라를 부드럽게 이동시켰습니다.

```swift
private func setupCamera() {
    let cameraNode = SKCameraNode()
    cameraNode.position = CGPoint(x: size.width / 2, y: size.height / 2)
    addChild(cameraNode)
    camera = cameraNode
}

private func placeBlockSuccess() {
    // ... 블록 배치 처리 ...
    
    // 카메라 이동
    if let camera = camera {
        let newCameraY = camera.position.y + block.size.height
        let moveCamera = SKAction.moveTo(y: newCameraY, duration: 0.3)
        moveCamera.timingMode = .easeInEaseOut
        camera.run(moveCamera)
    }
}
```

### 6. SwiftUI와 SpriteKit 통합 (SpriteView)

SwiftUI의 `SpriteView`를 사용해서 SKScene을 SwiftUI 뷰 계층에 포함시켰습니다.

게임 결과(골드 획득량)는 클로저 콜백으로 SwiftUI에 전달해서 EffectLabel을 표시합니다.

```swift
struct StackGameView: View {
    @State private var stackGame: StackGame
    @State private var scene: StackGameScene
    @State private var effectLabels: [EffectLabelData] = []

    var body: some View {
        GeometryReader { geometry in
            VStack(spacing: 0) {
                GameToolBar(...)  // SwiftUI 툴바
                
                ZStack {
                    SpriteView(scene: scene)  // SpriteKit 게임 영역
                    
                    // 골드 획득 이펙트 (SwiftUI)
                    ForEach(effectLabels) { effectLabel in
                        EffectLabel(value: effectLabel.value, ...)
                            .position(effectLabel.position)
                    }
                }
            }
            .onAppear {
                scene.onBlockDropped = { gold in
                    showEffectLabel(at: randomPosition, value: gold)
                }
            }
        }
    }
}
```

### 7. CharacterScene으로 캐릭터 애니메이션 구현

메인 화면의 캐릭터 애니메이션도 SpriteKit으로 구현했습니다.

`SKAction.sequence`를 활용해서 일정 간격으로 눈을 깜빡이고, 골드 획득 시 웃는 애니메이션을 재생합니다.

```swift
final class CharacterScene: SKScene {
    private var characterSprite: SKSpriteNode?

    private var idleTexture: SKTexture {
        SKTexture(imageNamed: "\(user.career.characterImagePrefix)_default")
    }
    private var blinkTexture: SKTexture {
        SKTexture(imageNamed: "\(user.career.characterImagePrefix)_close")
    }
    private var smileTexture: SKTexture {
        SKTexture(imageNamed: "\(user.career.characterImagePrefix)_smile")
    }

    /// 깜빡임 애니메이션 (3.5초마다 반복)
    private func startBlinking() {
        guard let sprite = characterSprite else { return }
        
        let blink = SKAction.sequence([
            SKAction.wait(forDuration: 3.5),
            SKAction.setTexture(blinkTexture),
            SKAction.wait(forDuration: 0.1),
            SKAction.setTexture(idleTexture),
        ])
        sprite.run(.repeatForever(blink), withKey: "blink")
    }

    /// 웃음 애니메이션 (골드 획득 시 호출)
    func playSmile() {
        guard let sprite = characterSprite else { return }
        
        sprite.removeAction(forKey: "blink")
        let smile = SKAction.sequence([
            SKAction.setTexture(smileTexture),
            SKAction.wait(forDuration: 0.5),
            SKAction.setTexture(idleTexture),
            SKAction.run { [weak self] in self?.startBlinking() }
        ])
        sprite.run(smile, withKey: "smile")
    }
}
```

---

## **Result (결과)**

SpriteKit의 물리 엔진 덕분에 중력·충돌 시뮬레이션을 직접 구현하지 않고도 자연스러운 블록 쌓기 게임을 만들 수 있었습니다.

블록이 떨어질 때의 가속감, 쌓였을 때의 안정감이 물리 엔진 없이는 구현하기 어려웠을 것입니다.

게임 로직(StackGame)과 렌더링(StackGameScene)을 분리한 덕분에, 피버 시스템이나 버프 효과 같은 기능을 추가할 때 Scene 코드를 건드리지 않고 모델만 수정하면 되어서 유지보수가 수월했습니다.

또한 `SpriteView`를 통해 SwiftUI 앱에 SpriteKit Scene을 자연스럽게 통합할 수 있어서, 게임 영역은 SpriteKit으로, UI(툴바, 이펙트 라벨)는 SwiftUI로 구현하는 하이브리드 구조가 가능했습니다.

---

## **관련 링크**

### 프로토타입 및 물리 엔진 검증
| PR | 제목 |
|----|------|
| [#10](https://github.com/boostcampwm2025/iOS01-Hmm/pull/10) | 물리엔진을 이용한 게임 구현 가능성을 검증합니다. |

### 데이터 쌓기 게임 (StackGame)
| PR | 제목 |
|----|------|
| [#89](https://github.com/boostcampwm2025/iOS01-Hmm/pull/89) | BlockItem 컴포넌트를 구현합니다. |
| [#88](https://github.com/boostcampwm2025/iOS01-Hmm/pull/88) | 물건 쌓기 게임로직을 구현합니다. |
| [#92](https://github.com/boostcampwm2025/iOS01-Hmm/pull/92) | 물건 쌓기 게임 로직을 구현합니다. |
| [#110](https://github.com/boostcampwm2025/iOS01-Hmm/pull/110) | 물건 쌓기 게임 화면을 구현합니다. |

### 캐릭터 애니메이션
| PR | 제목 |
|----|------|
| [#156](https://github.com/boostcampwm2025/iOS01-Hmm/pull/156) | 메인화면에 캐릭터를 표시합니다. |
