Suites is supported for iOS/macOS platforms and Android platform

iOS/macOS
---

Documentation: [iOS](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSUserDefaults_Class/index.html#//apple_ref/occ/instm/NSUserDefaults/initWithSuiteName:)/[macOS](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSUserDefaults_Class/index.html#//apple_ref/occ/instm/NSUserDefaults/initWithSuiteName:)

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

Android platform has two different API calls to acquire preferences object.

* Default preference:

```java
SharedPreferences preferences = PreferenceManager.getDefaultSharedPreferences(context);
```

* Named preference:

```java
public static final String PREF_FILE_NAME = "PrefFile";
SharedPreferences preferences = getSharedPreferences(PREF_FILE_NAME, MODE_PRIVATE);
```

When you're asking for suite from app preferences plugin, you'll get a named shared preference.

Example:

```javascript
var appPrefs = plugins.appPreferences;
var suitePrefs = appPrefs.suite("group.com.yourgroup");
suitePrefs.store ("alarmTime", "It worked!").then (…)
```