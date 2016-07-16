Suites
=====

Suites is supported for iOS/macOS platforms and Android platform

iOS/macOS
---

This [SO link](http://stackoverflow.com/questions/24118918/sharing-data-between-an-ios-8-share-extension-and-main-app) contains detailed information how to setup iOS/macOS suite. Here is copy for your convenience:

1. Open your main app target > Capabilities > App Groups set to on
1. Add a new app group and make sure it is ticked (e.g. group.com.seligmanventures.LightAlarmFree)
1. Open your watch target (the one with Capabilities tab) > App Groups set to on
1. Add a new app group and make sure it is ticked (e.g. group.com.seligmanventures.LightAlarmFree - but must be the same name as group above)
1. Save data to the group as follows:

Javascript
```javascript
var appPrefs = plugins.appPreferences;
var suitePrefs = appPrefs.suite("group.com.yourgroup");
suitePrefs.store ("alarmTime", "It worked!").then (…)
```

Swift
```swift
var defaults = NSUserDefaults(suiteName: "group.com.yourgroup")
defaults?.setObject("It worked!", forKey: "alarmTime")
defaults?.synchronize()
```

Obj-C
```objective-c
NSUserDefaults *shared = [[NSUserDefaults alloc] initWithSuiteName:@"group.com.yourgroup"];
[shared setObject:@"It worked!" forKey:@"alarmTime"];
[shared synchronize];
```

6. Retrieve data from the group as follows:

```javascript
var appPrefs = plugins.appPreferences;
var suitePrefs = appPrefs.suite("group.com.yourgroup");
suitePrefs.fetch ("alarmTime").then (…)
```

```swift
var defaults = NSUserDefaults(suiteName: "group.com.yourgroup") 
defaults?.synchronize()

// Check for null value before setting
if let restoredValue = defaults!.stringForKey("alarmTime") {
    myLabel.setText(restoredValue)
}
else {
    myLabel.setText("Cannot find value")
}
```

```objective-c
NSUserDefaults *shared = [[NSUserDefaults alloc] initWithSuiteName:@"group.com.yourgroup"];
id value = [shared valueForKey:@"alarmTime"];
NSLog(@"%@",value);
```

Android
---

