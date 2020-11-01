### [UICollectionViewCell Dynamic Height](https://corykim0829.github.io/ios/UICollectionViewCell-dynamic-height/#)

<hr>


### IssueListCell 생성시 Swipe 동작 설정

#### 시도 #1 : 각 부분( CheckBox, Main, Close, Delete )을 UIView로 나누고 Width에 Constraint를 변경시켜 작동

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

  UIPangestureRecognizer 를 추가시키면서 **CollectionView의 상하 스크롤이 먹통이 되는 문제**가 있었다.

  UIPangestureRecognizer를 통해 넘어오는 translation 값을 일일이 계산해 주어야 되기 때문에 불편하다..

#### 시도 #2 : ScrollView를 바탕으로 Cell을 구현하고 UIScrollViewDelegate를 적용해 커스텀 페이징을 구현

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

​		Drag 이벤트의 경우 `scrollViewWillEndDragging` 을 통해 paging 동작을 커스텀하였다.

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

  ScrollView의 경우 xib 파일로 만들기 상당히 까다로웠다...

  XIB의 장점이 화면을 보면서 구성할 수 있다는 거라고 생각하는데 화면에서 보이지 않는 부분에 대한 컨트롤이 힘들었다..


<hr>

