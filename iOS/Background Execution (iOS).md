

- [Background Execution](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html)
- [Intro to iOS 9 Background Execution and Fetch](https://blog.newrelic.com/2016/01/13/ios9-background-execution/)
- [Background Modes in iOS Tutorial](https://www.raywenderlich.com/29948/backgrounding-for-ios)

## Xamarin

- [Backgrounding - Xamarin](https://developer.xamarin.com/guides/ios/application_fundamentals/backgrounding/)
- [iOS Backgrounding with Tasks - Xamarin](https://developer.xamarin.com/guides/ios/application_fundamentals/backgrounding/part_3_ios_backgrounding_techniques/ios_backgrounding_with_tasks/#background_transfers)

### Фоновые задачи в iOS

UIApplication.SharedApplication.BeginBackgroundTask(() => {});
UIApplication.SharedApplication.EndBackgroundTask (taskID);
