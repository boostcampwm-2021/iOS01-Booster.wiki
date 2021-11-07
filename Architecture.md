## MVVM
<img width="840" alt="스크린샷 2021-11-03 오후 9 48 38" src="https://user-images.githubusercontent.com/48645631/140062772-17f44f6b-6729-4554-b7c0-872eaf8e50dc.png"><br>

### Models
- Coordinate
  MileStone, 이동 경로 등을 그리기 위한 위도, 경도를 가지고 있는 모델

- MileStone
  촬영한 사진 데이터와 위도, 경도를 가지고 있는 모델

- TrackingModel
  걷기 트래킹(B) 화면 전체를 관통하는 Model 객체. CoreData에 해당 객체를 저장한다

- User
  앱 초기 화면에서 작성 받는 사용자의 개인정보 모델. 해당 정보를 바탕으로 칼로리 소모를 계산을 할 수 있다. CoreData에 해당 객체를 저장한다

### ViewModel
- TrackingProgressViewModel
  TrackingProgressViewController에서 사용될 ViewModel

### CoreData
- Tracking
  Tracking 종료 후 작성된 기록(제목, 메모 포함). 해당 기록은 Feed 탭에서 리스트를 보여줄때도 사용

- User
  앱 초기 화면에서 작성받는 사용자의 개인정보 모델. 해당 정보를 바탕으로 마이페이지 및 운동 기록(칼로리 계산)에 이용한다

### RepositoryManager
- Persistant 저장소와 ViewModel 간의 데이터 전달을 위한 Repository