
### UIAlertController<br>
- [simpleAlert(title: String, message msg: String) -> UIAlertController](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIAlertController.simpleAlert)
- [alert(title: String, message: String, success: ((UIAlertAction) -> Void)? = nil, failure: ((UIAlertAction) -> Void)? = nil) -> UIAlertController](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/alert(title:-String,-message:-String,-success:-((UIAlertAction)----Void)%3F-=-nil,-failure:-((UIAlertAction)----Void)%3F-=-nil)----UIAlertController)

### UIColor<br>
- [var redValue: CGFloat](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIColor.redValue)
- [var greenValue: CGFloat](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIColor.greenValue)
- [var blueValue: CGFloat](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIColor.blueValue)
- [static let boosterOrange: UIColor](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIColor-Extension)
- [static let boosterLabel: UIColor](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIColor-Extension)
- [static let boosterBackground: UIColor](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIColor-Extension)

### UIFont<br>
- [bazaronite(size: CGFLoat) -> UIFont](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIFont.bazaronite)
- [notoSansKR(_ font: NotoSans, _ size: CGFloat) -> UIFont](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIFont.notoSansKR)

### UIButton<br>
- [setBackgroundColor(color: UIColor, for state: UIControl.state)](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIButton.setBackgroundColor)

### NSAttributedString<br>
- [makeAttributedString(text: String, font: UIFont, color: UIColor) -> NSAttributedString](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/NSAttributedString.makeAttributedString)


### TimeInterval
```swift
extension TimeInterval {
    private var seconds: Int {
        return Int(self) % 60
    }

    private var minutes: Int {
        return (Int(self) / 60) % 60
    }

    private var hours: Int {
        return Int(self) / 3600
    }

    func stringToMinutesAndSeconds() -> String {
        return "\(hours)h \(minutes)m"
    }
}
```

# Managers
### HealthStoreManager

```swift
import Foundation
import HealthKit

final class HealthStoreManager {

    static let shared = HealthStoreManager()

    private var healthStore: HKHealthStore?

    private init() {
        if HKHealthStore.isHealthDataAvailable() {
            healthStore = HKHealthStore()
            
        } else {
            return
        }
    }

    func requestAuthorization() {
        guard let activeEnergyBurned     = HKSampleType.quantityType(forIdentifier: .activeEnergyBurned),
              let distanceWalkingRunning = HKSampleType.quantityType(forIdentifier: .distanceWalkingRunning),
              let stepCount              = HKSampleType.quantityType(forIdentifier: .stepCount) else { return }

        let shareTypes = Set([activeEnergyBurned, distanceWalkingRunning, stepCount])
        let readTypes  = Set([activeEnergyBurned, distanceWalkingRunning, stepCount])

        healthStore?.requestAuthorization(toShare: shareTypes, read: readTypes) { (success, error) in
            guard error != nil,
                  success else { return }

        }
    }

    func requestStatisticsCollectionQuery(type: HKQuantityType, predicate: NSPredicate, interval: DateComponents, anchorDate: Date, completion: @escaping (HKStatisticsCollection) -> Void) {
        let query = HKStatisticsCollectionQuery(
            quantityType: type,
            quantitySamplePredicate: predicate,
            options: .cumulativeSum,
            anchorDate: anchorDate,
            intervalComponents: interval
        )

        query.initialResultsHandler = { _, hkStatisticsCollection, _ in
            if let hkStatisticsCollection = hkStatisticsCollection {
                completion(hkStatisticsCollection)
            }
        }

        healthStore?.execute(query)
    }

    func requestStatisticsQuery(type: HKQuantityType, predicate: NSPredicate, completion: @escaping (HKStatistics) -> Void) {
        let query = HKStatisticsQuery(
            quantityType: type,
            quantitySamplePredicate: predicate,
            options: [.cumulativeSum, .duration]) { _, statistics, _ in
            if let statistics = statistics {
                completion(statistics)
            }
        }

        healthStore?.execute(query)
    }
    
}
```
[Core Data Manager(a.k.a repository manager)](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/Core-Data-Manager)
