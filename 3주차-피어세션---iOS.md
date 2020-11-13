# 3주차 피어세션
## 👩🏻‍💻 멤버 🧑🏻‍💻 🐵

S011 김신우  
S023 서명렬  
S029 심영민  
S035 유시형  
S046 장임호  
S054 조송주  

### 회의 그룹 
2조  
7조  
15조  


## 활동 과정
- 각자의 구현 방법을 공유
- 구현 중 이슈에 대해 토론

<br>

## 📖 활동 내용
### 이슈
#### 이슈 목록 레이블 표현 방법
- collectionView에 레이블 셀을 넣는다
#### CollectionView self-sizing header/cell 
- https://devmjun.github.io/archive/CollectionView-Pinterest
- estimatedSize 설정 후 preferredLayoutAttributesFitting 함수 재정의를 통해서
#### BottomSheet 올리면 blur 처리
- visual effect 뷰를 tabbar controller에 씌우고 상세이슈 화면 컨트롤러의 viewDidDisappear에서 remove from superview를 호출한다
- visual effect 뷰 content / navigation bar 에 각각 주는 방법도 사용
#### 네트워크를 통해 데이터 받아오기
- 한번에? 아니면 화면마다?
- 15조 : Issue, Label, Milestone, User를 각 각 따로 받아서 조합한 뒤 사용(최대한 작은 데이터를 주고받으려 했습니다.)
- 15조: 화면마다 데이터를 받아와서 뷰에 뿌려주는 식으로 구현
#### 이슈 목록 cell swipe 및 편집 뷰 구현 방법
- 명렬님 & 송주님 팀: reusable뷰를 만든 후 뷰가 보여지는 부분과 가려지는 부분을 만든후 transform으로 각각의 뷰를 보여주도록 한다.
- 임호님 & 영민님 팀: scroll 뷰에 각 뷰를 담아서 content offset을 바꿔주는 방법으로 조정. 
### 🔖 팁
- 커피빈 강남역 12번출구점은 피어세션 하기에 상당히 시끄럽다..
- 오늘 너무 시끄러워서 죄송합미당 ㅠㅠ

<br>