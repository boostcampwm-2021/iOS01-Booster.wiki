## MVVM? or Clean-Architecture 고찰에 대한 결과

### Clean-Architecture에서 변경해야 했던 이유
- 과연 우리가 Repository가 필요한가?
    - 서비스와 퍼시스턴스를 요청할 싱글톤이 있었기 때문에 사실 레포지토리의 역할을 대체하고 있어서 레포지토리의 존재 이유에 대하여 의심하기 시작했다.
    - 네트워크 로직이 없고 내장 프레임워크를 사용하는 싱글톤 서비스들에서, 꼭 레파지토리로 나누어서 처리를 해야하는 부분이 있을까? 생각하면 그저 데이터를 옮기는 작업만이 존재했음 -> 그러면 형태를 조금 바꿔서 설계하자 결론

- MVVM(Clean Architecture 보다는 우리에게 맞게 아키텍처를 변경)
    - <img src=https://i.imgur.com/Q76DZv1.png, width=500><br>
    - Repository가 없어짐으로 인해서 기존의 Clean-Architecture 라고 말할 수 없는 구조가 되었다.
    그러나 각 Manager들에 접근할 존재는 필요했고, 해당 로직을 ViewModel에서 모두 처리하기에는 ViewModel의 크기가 커지기에 UseCase를 남겨두고 해당 비지니스 로직을 UseCase에서 처리했다.
- 최종 v1
    - <img src=https://i.imgur.com/jWSc76d.png, width=500><br>

### HealthStoreManager, CoreDataManager를 싱글톤으로 구현한 이유?
- 싱글톤으로 가져간 이유?
    - HealthKit의 HKHealthStore와 CoreData의 Persistent 모두 앱의 생명주기와 유사하게 길게 사용되는(long-lived objects) 객체들이다.

        이것들을 필요할 때마다 객체들을 인스턴스화하여 사용하고 deinit시키기 보다는
        객체를 한번 만들고 난 후 해당 객체의 레퍼런스를 넘겨 이용하는 것이 오히려 좋다고 한다.
        
        오히려 매번 필요할 때마다 인스턴스화 시켜서 접근한다면 여러 곳에서 접근 할 여지가 생기고 메모리 누수 또한 싱글톤에 비해 더 많이 생길 수 있다.
        
        > 출처: [Setting Up HealthKit](https://developer.apple.com/documentation/healthkit/setting_up_healthkit), [Setting Up Core Data Stack](https://developer.apple.com/documentation/coredata/setting_up_a_core_data_stack)

- 주의사항
    - 기본적으로 CoreData는 main 스레드에서 동작한다.
    CoreData의 경우에는 `backgroundContext.perform` 을 수행하였을 때 같은 시기에 같은 Data를 작성하게 되면 오류가 발생한다고 한다.