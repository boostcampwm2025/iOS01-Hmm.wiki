## **Situation (상황)**

팀원과 함께 "개발자 키우기" 육성 시뮬레이션 게임을 기획 및 개발하게 되었습니다.

게임 특성상 4종의 미니게임(코드짜기, 언어 맞추기, 버그 피하기, 데이터 쌓기), 상점·스킬·미션·커리어 등 다양한 탭 화면이 필요했고, 피그마 디자인 단계에서 버튼·카드·세그먼트 컨트롤·팝업 등 동일한 UI 패턴이 여러 화면에서 반복되는 것을 확인했습니다.

4명이 동시에 각자 화면을 개발하면 스타일·동작이 제각각이 될 수 있었고, 이후 디자인 변경 시 모든 화면을 일일이 수정해야 하는 비효율이 예상되었습니다.

이에 프로젝트 초기 기획 단계부터 컴포넌트 단위로 UI를 분리하고, 재사용 가능한 디자인 시스템을 먼저 구축하기로 결정하였습니다.

---

## **Task (과제)**

프로젝트 시작 전에 피그마 디자인을 분석해 공통 UI 요소를 추출하고, DesignSystem 폴더 구조와 컴포넌트 인터페이스를 먼저 설계해야 했습니다.

ViewBuilder·ViewModifier를 활용해 유연한 API를 제공하고, AppColors·Constant 등 디자인 토큰을 정의해 4명이 동시에 개발해도 일관된 스타일을 유지할 수 있는 구조를 만드는 것이 목표였습니다.

---
## **Action (행동)**

### 1. 디자인 시스템 기반 구축

피그마 디자인을 분석해 공통 UI 요소를 추출하고, DesignSystem 폴더 구조를 먼저 설계했습니다.

컬러 시스템은 Asset Catalog Color Set vs 코드(Hex/Extension) 관리 방식을 비교 검토 후, Asset Catalog를 선택했습니다.

Gray/Orange/Beige 100~700 단계로 `AppColors` enum을 정의해 일관된 색상 사용을 보장했습니다.

```swift
enum AppColors {
    // Gray 100 ~ 700
    static let gray100 = Color("Gray100")
    static let gray500 = Color("Gray500")
    
    // Orange 100 ~ 700
    static let orange300 = Color("Orange300")
    static let orange500 = Color("Orange500")
    
    // Beige 100 ~ 400
    static let beige100 = Color("Beige100")
    
    // Accent Colors
    static let accentGreen = Color("AccentGreen")
}
```

### 2. Popup 컴포넌트 설계

팝업 내용이 화면마다 다르므로, ViewBuilder 클로저 방식과 View 인스턴스 직접 전달 방식의 이중 초기화 패턴을 적용했습니다.

```swift
struct Popup<ContentView: View>: View {
    let title: String
    let contentView: ContentView

    // 방식 1: ViewBuilder 클로저 - 인라인 작성에 적합
    init(title: String, @ViewBuilder contentView: () -> ContentView) {
        self.title = title
        self.contentView = contentView()
    }

    // 방식 2: View 인스턴스 직접 전달 - 미리 정의된 View 재사용
    init(title: String, contentView: ContentView) {
        self.title = title
        self.contentView = contentView
    }
}
```

사용 예시:

```swift
// 방식 1: 인라인 클로저
Popup(title: "튜토리얼") {
    VStack {
        Text("당신은 취직에 실패한 개발자...")
        TextField("닉네임", text: $nickname)
        HStack {
            MediumButton(title: "바로 시작", isFilled: false) { }
            MediumButton(title: "튜토리얼", isFilled: true) { }
        }
    }
}

// 방식 2: 미리 정의된 View
let customContent = VStack { ... }
Popup(title: "팝업 타이틀", contentView: customContent)
```

### 3. Toast ViewModifier

ViewModifier를 활용해 `.toast(isShowing:message:duration:)` 형태의 선언적 API를 제공했습니다.

```swift
struct Toast: ViewModifier {
    @Binding var isShowing: Bool
    let message: String
    let duration: Double

    @State private var showContent: Bool = false
    @State private var opacity: Double = 0

    func body(content: Content) -> some View {
        ZStack {
            content
            if showContent {
                VStack {
                    Spacer()
                    Text(message)
                        .textStyle(.callout)
                        .padding(.horizontal, 16)
                        .padding(.vertical, 10)
                        .background(AppColors.orange300)
                        .cornerRadius(6)
                        .frame(maxWidth: UIScreen.main.bounds.width * 0.7)
                        .opacity(opacity)
                }
            }
        }
        .onChange(of: isShowing) { _, newValue in
            if newValue {
                showContent = true
                withAnimation(.easeOut(duration: 0.3)) { opacity = 1 }
                
                DispatchQueue.main.asyncAfter(deadline: .now() + duration) {
                    withAnimation(.easeIn(duration: 0.3)) { opacity = 0 }
                    DispatchQueue.main.asyncAfter(deadline: .now() + 0.3) {
                        showContent = false
                        isShowing = false
                    }
                }
            }
        }
    }
}
```

View Extension으로 간결한 API 제공:

```swift
extension View {
    func toast(isShowing: Binding<Bool>, message: String, duration: Double = 1.5) -> some View {
        self.modifier(Toast(isShowing: isShowing, message: message, duration: duration))
    }
}

// 사용 예시
Text("메인 화면")
    .toast(isShowing: $showToast, message: "저장되었습니다!")
```

### 4. MissionCard 조합형 구조

MissionCard를 MissionCardContentView, MissionCardButton, CurrencyLabel 등 작은 컴포넌트로 분리해 조합하는 구조로 설계했습니다.

ButtonState enum으로 상태별 UI를 분기하고, 상위 View에서 상태를 제어합니다.

```swift
extension MissionCardButton {
    enum ButtonState: Equatable {
        case claimable                              // 획득 가능
        case claimed                                // 달성 완료
        case inProgress(currentValue: Int, totalValue: Int)  // 진행 중
        
        var title: String {
            switch self {
            case .claimable: return "획득하기"
            case .claimed: return "달성 완료"
            case .inProgress(let current, let total):
                return "\((Double(current) / Double(total) * 100).formatted())%"
            }
        }
        
        var backgroundColor: Color {
            switch self {
            case .claimable: return AppColors.accentGreen
            case .claimed: return AppColors.gray100
            case .inProgress: return .white
            }
        }
        
        var isEnabled: Bool {
            return self == .claimable
        }
    }
}
```

MissionCard 조합 구조:

```swift
struct MissionCard: View {
    let title: String
    let reward: Cost
    let imageName: String
    let condition: String
    let buttonState: MissionCardButton.ButtonState
    var onButtonTap: (() -> Void)?

    var body: some View {
        MissionCardContentView(
            title: title,
            reward: reward,
            imageName: imageName,
            condition: condition,
            buttonState: buttonState,
            onButtonTap: onButtonTap
        )
        .padding(.all, 10)
        .frame(height: 180)
        .background { Rectangle().fill(AppColors.beige100) }
    }
}

// 사용 예시
MissionCard(
    title: "탭따구리",
    reward: .init(gold: 15),
    imageName: "mission_trophy_gold",
    condition: "탭 10,000회 달성",
    buttonState: .inProgress(currentValue: 7356, totalValue: 10000)
)
```

### 5. Constant enum 패턴

모든 컴포넌트에 private enum Constant를 적용해 매직 넘버를 제거하고, 스타일 값을 한 곳에서 관리했습니다.

```swift
private enum Constant {
    static let cornerRadius: CGFloat = 8
    static let lineWidth: CGFloat = 2

    enum Padding {
        static let titleTop: CGFloat = 20
        static let contentBottom: CGFloat = 20
    }
    
    enum Color {
        static let selectedBackground = AppColors.orange500
        static let unselectedBackground = AppColors.gray100
    }
}
```

---

## Result (결과)

초기에 디자인 시스템과 컴포넌트 구조를 먼저 잡아둔 덕분에, 4명의 팀원이 각자 다른 화면을 개발하면서도 일관된 UI를 유지할 수 있었습니다. 새로운 화면을 만들 때 Popup, Toast, SegmentControl 같은 기존 컴포넌트를 조합하기만 하면 되어서 개발 속도가 눈에 띄게 빨라졌고, 중간에 디자인 수정이 있을 때도 컴포넌트 파일 한 곳만 고치면 전체 앱에 반영되어 유지보수가 수월했습니다.

특히 MissionCard처럼 여러 작은 컴포넌트를 조합하는 패턴을 적용하면서, 복잡한 UI도 레고 블록 쌓듯이 구성할 수 있다는 점을 체감했습니다. `@Binding`으로 상태를 상위 View에 위임하는 설계 덕분에 컴포넌트는 표현에만 집중하고, 비즈니스 로직은 화면 단에서 관리하는 명확한 역할 분리가 가능했습니다.

이 경험을 통해 SwiftUI의 ViewBuilder와 ViewModifier를 활용한 선언적 API 설계 역량을 키웠고, "처음에 구조를 잘 잡아두면 나중에 편하다"는 것을 몸소 느꼈습니다.

---

## **관련 링크**

### 디자인 시스템 기반
| PR | 제목 |
|----|------|
| [#38](https://github.com/boostcampwm2025/iOS01-Hmm/pull/38) | 디자인 시스템 구조를 설계합니다.
| [#75](https://github.com/boostcampwm2025/iOS01-Hmm/pull/75) | 컬러 시스템을 구현합니다.

### 핵심 UI 컴포넌트
| PR | 제목 |
|----|------|
| [#86](https://github.com/boostcampwm2025/iOS01-Hmm/pull/86) | DefaultSegmentControl 컴포넌트를 구현합니다.
| [#93](https://github.com/boostcampwm2025/iOS01-Hmm/pull/93) | WorkItemButton, WorkSegmentControl 컴포넌트를 구현합니다.
| [#91](https://github.com/boostcampwm2025/iOS01-Hmm/pull/91) | ProgressBar 컴포넌트를 구현합니다.
| [#116](https://github.com/boostcampwm2025/iOS01-Hmm/pull/116) | Popup 컴포넌트를 구현합니다.
| [#173](https://github.com/boostcampwm2025/iOS01-Hmm/pull/173) | Toast 컴포넌트를 구현합니다.

### 카드·버튼 컴포넌트
| PR | 제목 |
|----|------|
| [#74](https://github.com/boostcampwm2025/iOS01-Hmm/pull/74) | CurrencyLabel 컴포넌트를 구현합니다.
| [#95](https://github.com/boostcampwm2025/iOS01-Hmm/pull/95) | LargeButton 컴포넌트를 구현합니다.
| [#98](https://github.com/boostcampwm2025/iOS01-Hmm/pull/98) | SmallButton 컴포넌트를 구현합니다.
| [#99](https://github.com/boostcampwm2025/iOS01-Hmm/pull/99) | MediumButton 컴포넌트를 구현합니다.
| [#97](https://github.com/boostcampwm2025/iOS01-Hmm/pull/97) | QuizButton 컴포넌트를 구현합니다. 
| [#101](https://github.com/boostcampwm2025/iOS01-Hmm/pull/101) | HousingCard 컴포넌트를 구현합니다.
| [#107](https://github.com/boostcampwm2025/iOS01-Hmm/pull/107) | MissionCard 컴포넌트를 구현합니다.

### 기타 컴포넌트
| PR | 제목 |
|----|------|
| [#77](https://github.com/boostcampwm2025/iOS01-Hmm/pull/77) | StatusBar 컴포넌트를 구현합니다.
| [#78](https://github.com/boostcampwm2025/iOS01-Hmm/pull/78) | TabBar 컴포넌트를 구현합니다.
| [#79](https://github.com/boostcampwm2025/iOS01-Hmm/pull/79) | GameToolBar 컴포넌트를 구현합니다.
| [#84](https://github.com/boostcampwm2025/iOS01-Hmm/pull/84) | EffectLabel 컴포넌트를 구현합니다.
| [#96](https://github.com/boostcampwm2025/iOS01-Hmm/pull/96) | CareerProgressBar 컴포넌트를 구현합니다.
