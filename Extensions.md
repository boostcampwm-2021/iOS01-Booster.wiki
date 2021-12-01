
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

### UIResponder
```swift
//
//  UIResponder+Extension.swift
//  Booster
//
//  Created by Hani on 2021/11/08.
//

import UIKit

extension UIResponder {
    static var identifier: String {
        String(describing: self)
    }
}

```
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
### HealthStoreManager (Deprecated)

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

### HealthKitManager
```swift
//
//  HealthKitManager.swift
//  Booster
//
//  Created by Hani on 2021/11/23.
//

import Foundation
import HealthKit
import RxSwift

typealias HealthQuantityType = HealthKitManager.HealthQuantityType
typealias HealthUnit = HealthKitManager.HealthUnit

final class HealthKitManager {
    enum HealthQuantityType: CaseIterable {
        case steps, runing, energy

        var quantity: HKQuantityType? {
            switch self {
            case .steps: return .quantityType(forIdentifier: .stepCount)
            case .runing: return .quantityType(forIdentifier: .distanceWalkingRunning)
            case .energy: return .quantityType(forIdentifier: .activeEnergyBurned)
            }
        }
    }

    enum HealthUnit: CaseIterable {
        case count, kilometer, calorie
        var unit: HKUnit {
            switch self {
            case .count: return .count()
            case .kilometer: return .meterUnit(with: .kilo)
            case .calorie: return .kilocalorie()
            }
        }
    }

    enum HealthKitError: Error {
        case optionalCasting
        case removeAllDataFail
    }

    static let shared = HealthKitManager()

    private var healthStore: HKHealthStore?

    private init() {
        if HKHealthStore.isHealthDataAvailable() {
            healthStore = HKHealthStore()
        }
    }

    func requestAuthorization(shareTypes: Set<HKSampleType>, readTypes: Set<HKSampleType>) -> Single<Bool> {

        return Single.create { [weak self] single in
            self?.healthStore?.requestAuthorization(toShare: shareTypes, read: readTypes) { (success, error) in
                guard error == nil
                else { return  }

                return single(.success(success))
            }

            return Disposables.create()
        }
    }

    func requestStatisticsCollectionQuery(type: HKQuantityType,
                                          predicate: NSPredicate,
                                          interval: DateComponents,
                                          anchorDate: Date) -> Single<HKStatisticsCollection> {
        return Single.create { [weak self] single in
            let query = HKStatisticsCollectionQuery(
                quantityType: type,
                quantitySamplePredicate: predicate,
                options: .cumulativeSum,
                anchorDate: anchorDate,
                intervalComponents: interval
            )

            query.initialResultsHandler = { _, hkStatisticsCollection, _ in
                if let hkStatisticsCollection = hkStatisticsCollection {
                    return single(.success(hkStatisticsCollection))
                }
            }

            self?.healthStore?.execute(query)

            return Disposables.create()
        }
    }

    func requestStatisticsQuery(type: HKQuantityType, predicate: NSPredicate) -> Single<HKStatistics?> {
        return Single.create { [weak self] single in
            let query = HKStatisticsQuery(
                quantityType: type,
                quantitySamplePredicate: predicate,
                options: [.cumulativeSum, .duration]) { _, statistics, _ in
                    return single(.success(statistics))
                }

            self?.healthStore?.execute(query)

            return Disposables.create()
        }
    }

    func save(count: Double,
              start: Date,
              end: Date,
              quantity: HealthQuantityType,
              unit: HealthUnit) {
        guard let healthStore = healthStore,
                let type = quantity.quantity
        else { return }

        let unit = unit.unit
        let countQuantity = HKQuantity(unit: unit, doubleValue: count)
        let sample = HKQuantitySample(type: type,
                                      quantity: countQuantity,
                                      start: start,
                                      end: end)

        healthStore.save(sample) { _, _ in }
    }
    
    func removeAll(completion: @escaping (Result<Int, Error>) -> Void) {
        var removedCount = 0

        guard let healthStore = healthStore
        else {
            completion(.failure(HealthKitError.optionalCasting))
            return
        }

        let predicate = HKQuery.predicateForObjects(from: HKSource.default())

        for type in HealthQuantityType.allCases {
            guard let quantity = type.quantity
            else { continue }

            healthStore.deleteObjects(of: quantity, predicate: predicate) { (isDeleted, count, error) in
                if !isDeleted,
                   let error = error {
                    completion(.failure(error))
                    return
                }

                removedCount += count
            }
        }
        completion(.success(removedCount / HealthQuantityType.allCases.count))
    }
}
```
