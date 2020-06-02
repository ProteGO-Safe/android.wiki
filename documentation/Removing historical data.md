User can clear historical data collected by Exposure Notification Framework and the app.

Steps:

- PWA requests deleting all data
  - JS Bridge UseCase: [OnSetBridgeDataUseCase](/ProteGO-Safe/android/tree/release/4.1.0-rc.1/domain/src/main/java/pl/gov/mc/protegosafe/domain/usecase/OnSetBridgeDataUseCase.kt)
  - JS Bridge Data Type:  [OutgoingBridgeDataType.REQUEST_CLEAR_EXPOSURE_NOTIFICATIONS_DATA](/ProteGO-Safe/android/tree/release/4.1.0-rc.1/domain/src/main/java/pl/gov/mc/protegosafe/domain/model/IncomingBridgeDataType.kt)
- Clear local database
  - UseCase: [ClearExposureNotificationDataUseCase](/ProteGO-Safe/android/tree/release/4.1.0-rc.1/domain/src/main/java/pl/gov/mc/protegosafe/domain/usecase/ClearExposureNotificationDataUseCase.kt)
  - Repository function: [ExposureRepository.nukeDb()](/ProteGO-Safe/android/tree/release/4.1.0-rc.1/domain/src/main/java/pl/gov/mc/protegosafe/domain/repository/ExposureRepository.kt)
  - Repository implementation: [ExposureRepositoryImpl.nukeDb()](/ProteGO-Safe/android/tree/release/4.1.0-rc.1/data/src/main/java/pl/gov/mc/protegosafe/data/repository/ExposureRepositoryImpl.kt)
- Redirect user to Exposure Notification Framework settings page, where they can clear data collected by Exposure Notification Framework
  - View function: [HomeFragment.requestClearData()](/ProteGO-Safe/android/tree/release/4.1.0-rc.1/app/src/main/java/pl/gov/mc/protegosafe/ui/home/HomeFragment.kt)