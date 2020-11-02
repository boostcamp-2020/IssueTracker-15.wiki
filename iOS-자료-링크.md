### [UICollectionViewCell Dynamic Height](https://corykim0829.github.io/ios/UICollectionViewCell-dynamic-height/#)

<hr>

#  2020-11-01


# UILabel의 Height에 따라 Font 크기 동적으로 변경시키기



```swift
extension UILabel {
    func autoResizeFontWithHeight() {
        font = font.withSize(self.adjustedFontSizeWithHeight())
    }
    
    func adjustedFontSizeWithHeight() -> CGFloat {
        // attributes를 통해 현재 font를 기준으로 text를 표시하는데 필요한 Size(CGSize) 값을 받아온다.
        guard let textSize = text?.size(withAttributes: [.font: font!]) else { return font.pointSize }
        
        // line 수에 따라 font의 크기가 달라질 수 있기 때문에
        // 현재 Rect의 높이에 따른 비율을 구해
        // 적용할 실제 font크기를 받아온다.
        let numOfLines = numberOfLines > 0 ? CGFloat(numberOfLines) : 1
        let scale = bounds.height / (textSize.height * numOfLines)
        let actualFontSize = scale * font.pointSize
        
        return actualFontSize
    }
}
```

- 문제점 (주의사항) :

  text에 "\n" 가 명시되어 있는 경우 `text?.size(withAttributes: [.font:font!])` 시

  2줄에 해당하는 Size가 반환되기 때문에 "\n" 의 수 만큼 numberOfLine이 추가되는 효과를 가져

  원하는 사이즈보다 더 작은 크기를 얻게 된다.

- 해결방법?

  text에 "\n" 의 수를 카운트하여 numOfLines의 값을 조정해야 한다.

<hr>


# IssueListCell 생성시 Swipe 동작 설정

### 시도 #1 : 각 부분( CheckBox, Main, Close, Delete )을 UIView로 나누고 Width에 Constraint를 변경시켜 작동

- 방법
  UIPanGestureRecognizer를 추가한다.

```swift
   @objc func panAction(gesture: UIGestureRecognizer) {
        guard let panGesture = gesture as? UIPanGestureRecognizer else { return }

        switch panGesture.state {
        case .ended:
            onPanGestureEnded()
        case .began:
            closeGuideStartingConstant = closeGuideWidthConstraint.constant
            deleteGuideStartingConstant = deleteGuideWidthConstraint.constant
        case .changed:
            let translation = panGesture.translation(in: self)
            if translation.x < 0 {
                onLeftSwipe(value: -translation.x)
            } else {
                onRightSwipe(value: translation.x)
            }
        default:
            return
        }
    }

    private func onPanGestureEnded() {
        let limit = guideWidthLimit
        self.closeGuideWidthConstraint.constant = self.closeGuideWidthConstraint.constant > limit / 2 ? limit : 0
        self.deleteGuideWidthConstraint.constant = self.deleteGuideWidthConstraint.constant > limit / 2 ? limit : 0
        UIView.animate(withDuration: 0.3) {
            self.layoutIfNeeded()
        }
    }

    private func onLeftSwipe(value: CGFloat) {
        let firstValue = (value + closeGuideStartingConstant)
            .clamp(min: closeGuideWidthConstraint.constant, max: guideWidthLimit)
        closeGuideWidthConstraint.constant = firstValue
        let secondeValue = (value + closeGuideStartingConstant - guideWidthLimit + deleteGuideStartingConstant)
            .clamp(min: deleteGuideWidthConstraint.constant, max: guideWidthLimit)
        deleteGuideWidthConstraint.constant = secondeValue
    }

    private func onRightSwipe(value: CGFloat) {
        let firstValue = (deleteGuideStartingConstant - value).clamp(min: 0, max: guideWidthLimit)
        deleteGuideWidthConstraint.constant = firstValue
        let secondValue = (closeGuideStartingConstant - (value - deleteGuideStartingConstant)).clamp(min: 0, max: guideWidthLimit)
        closeGuideWidthConstraint.constant = secondValue
    }
```

- 문제점

  UIPangestureRecognizer 를 추가시키면서 CollectionView의 상하 스크롤이 먹통이 되는 문제가 있었다.

  UIPangestureRecognizer를 통해 넘어오는 translation 값을 일일이 계산해 주어야 되기 때문에 불편하다..

### 시도 #2 : ScrollView를 바탕으로 Cell을 구현하고 UIScrollViewDelegate를 적용해 커스텀 페이징을 구현

- 방법

  먼저 각 파트 ( checkBox, mainContent, closeBox, deleteBox) guideView를 추가하고

  checkBoxGuide의 경우는 isHidden을 통해 보여줄 수 있도록 하고 이 때 isScrollEnabled를 false로 설정하여 대응 하였다.

  (이 때 contentOffset을 zero로 설정해 checkbox와 maincontent만 보일 수 있도록 설정했다.)

```swift
    func showCheckBox(show: Bool) {
        cellHorizontalScrollView.contentOffset = CGPoint.zero
        cellHorizontalScrollView.isScrollEnabled = !show
        checkBoxGuideWidthConstraint.constant = show ? checkBoxGuideView.bounds.height * 0.5 : 0
        UIView.animate(withDuration: 0.5) {
            // AutoLayout을 통해 애니메이션 하려면 layoutIfNeeded를 animation에 설정해주면 된다.
            self.layoutIfNeeded()
            self.checkBoxButton.isHidden = !show
        }
    }
```

		Drag 이벤트의 경우 `scrollViewWillEndDragging` 을 통해 paging 동작을 커스텀하였다.

```swift
    func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
// 매개변수인 targetContentOffset가 가리키는 값을 설정하여 dragging이 끝났을 때 contentOffset을 어디로 이동시킬 지 결정할 수 있다.
        targetContentOffset.pointee = pagingTargetOffset(contentOffset: scrollView.contentOffset)
    }

    private func pagingTargetOffset(contentOffset: CGPoint) -> CGPoint {
// mainContent만 보여주는 경우
        if contentOffset.x >= 0 && contentOffset.x < closeBoxGuideView.bounds.width / 2 {
            return CGPoint.zero
        }
// closeBox 까지 보여주는 경우
        if contentOffset.x >= closeBoxGuideView.bounds.width / 2 &&
            contentOffset.x < closeBoxGuideView.bounds.width + deleteBoxGuideView.bounds.width / 2 {
            return CGPoint(x: closeBoxGuideView.bounds.width, y: 0)
        }
// deleteBox 까지 보여주는 경우
        return CGPoint(x: closeBoxGuideView.bounds.width + deleteBoxGuideView.bounds.width, y: 0)
    }
```

- 문제점 (불편한 점?)

  기본 동작은 편하게 구현되었으나...

  ScrollView의 경우 xib 파일로 만들기 상당히 까다로웠다...

  XIB의 장점이 화면을 보면서 구성할 수 있다는 거라고 생각하는데 화면에서 보이지 않는 부분에 대한 컨트롤이 힘들었다..


<hr>

# 2020-11-02

# Xib를 활용해 Custom View 상속

## IssueFilterView 에서 들어가는 세부조건 테이블 뷰 구현

<p align = "center">
<img src = "https://user-images.githubusercontent.com/34773827/97924749-7ed9a680-1da3-11eb-9c0e-1d67e247f058.png" height="500px">
<img src = "https://user-images.githubusercontent.com/34773827/97924811-9a44b180-1da3-11eb-9da3-42cb4878df03.png" height="500px">
<img src = "https://user-images.githubusercontent.com/34773827/97924833-a3358300-1da3-11eb-88b1-040172a0a059.png" height="500px">
</p>

서로 비슷한 구조를 가지는 셀을 3가지 구현할 때

처음에는 세 Cell 모두 각각 구현을 하였다.

하지만 이후 리펙토링 하는 과정에서 상속 구조 상에서 Interface Builder를 연결 가능하다는 것을 알게 되었다.

그래서 위 세가지 모두 가지고 있는 오른쪽 버튼에 대해 구현하는 `ConditionCellView` 를 `UITableViewCell` 을 상속하도록 구현하고

```swift
// 작성자 Cell, 레이블 Cell, 마일스톤 Cell 모두 오른쪽에 Check 이미지를 가지고 있으므로
// ConditiionCellView로 통합해 공통 동작을 구현한다.
class ConditionCellView: UITableViewCell {
    
    var choosen: Bool = false

  // Xib 상에서 부모에 해당하는 클래스에도 UI를 연결할 수 있다!
    @IBOutlet weak var checkImage: UIImageView!
    
    enum Constant {
        static let imageChecked = UIImage(systemName: "x.circle.fill")
        static let imageUnchecked = UIImage(systemName: "plus.circle")
        static let colorChecked = UIColor.gray
        static let colorUnChecked = UIColor.link
    }
  
    func setChoosen(_ choose: Bool) {
        choosen = choose
        checkImage.image = choose ? Constant.imageChecked : Constant.imageUnchecked
        checkImage.tintColor = choose ? Constant.colorChecked : Constant.colorUnChecked
    }
}
```

작성자(UserInfo), 레이블(Label), 마일스톤(Milestone) 각각은 자신의 뷰를 Configure 하는 코드만 구현하도록 했다.

```swift
class LabelConditionCellView: ConditionCellView {
    
    @IBOutlet weak var labelBadge: BadgeLabelView!
    
    // TODO: LabelViewModel
     override func configure() {
        super.configure()
         // 임시
        labelBadge.text = "Feature"
        labelBadge.setBackgroundColor(UIColor.cyan.cgColor)
        labelBadge.cornerRadiusRatio = 0.3
        labelBadge.setPadding(top: 5, left: 10, bottom: 5, right: 10)
        layoutIfNeeded()
     }
    
}

class UserConditionCellView: ConditionCellView {

    @IBOutlet weak var userImageLabel: UIImageView!
    @IBOutlet weak var userNameLabel: UILabel!
    
    // TODO: UserInfoViewModel
    override func configure() {
        super.configure()
        // 임시
        userNameLabel.text = "SHIVVVPP"
        layoutIfNeeded()
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        userNameLabel.autoResizeFontWithHeight()
    }
    
}

class MilestoneConditionCellView: ConditionCellView {

    @IBOutlet weak var milestoneLabel: UILabel!
    @IBOutlet weak var dueDateLabel: UILabel!
    
    // TODO: MilestoneViewModel
    override func configure() {
        super.configure()
        // 임시
        milestoneLabel.text = "스프린트 2"
        dueDateLabel.text = "Due by November 5, 2020"
        layoutIfNeeded()
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        milestoneLabel.autoResizeFontWithHeight()
        dueDateLabel.autoResizeFontWithHeight()
    }
    
}
```

<hr>
