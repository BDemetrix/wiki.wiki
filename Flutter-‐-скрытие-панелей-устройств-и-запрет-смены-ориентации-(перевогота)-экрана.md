## Для скрытия панелей при работе приложения

```dart
import 'package:flutter_native_splash/flutter_native_splash.dart';

void main() {
  WidgetsBinding widgetsBinding = WidgetsFlutterBinding.ensureInitialized();
  // Для скрытия панелей при работе приложения
  SystemChrome.setEnabledSystemUIMode(
    SystemUiMode.manual,
    overlays: [SystemUiOverlay.bottom, SystemUiOverlay.top],
  );
  // Полностю скрывает панели
  SystemChrome.setEnabledSystemUIMode(SystemUiMode.immersive);
  runApp(const MyApp());
}
```

## Запрет переворота экрана

В Flutter приложении вы можете запретить переворот экрана для всех устройств, используя свойство `orientation` в виджете `ScreenUtilInit`.

**1. Импортируйте `screen_util`:**

```dart
import 'package:flutter_screenutil/flutter_screenutil.dart';
```

**2. В файле `main.dart` оберните ваш `MaterialApp` или `CupertinoApp` в `ScreenUtilInit`:**

```dart
void main() {
  runApp(ScreenUtilInit(
    designSize: Size(360, 690), // Укажите размер дизайна
    minTextAdapt: true,
    splitScreenMode: true,
    builder: () => MyApp(),
  ));
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      // ... ваш код
    );
  }
}
```

**3. Установите `orientation` на `Portrait`:**

```dart
ScreenUtilInit(
  // ...
  orientation: Orientation.portrait,
  // ...
)
```

**Важно:**

* `designSize` - это размер экрана, на который вы разрабатываете приложение.
* `minTextAdapt` - если `true`, текст будет масштабироваться в соответствии с размером экрана.
* `splitScreenMode` - если `true`, приложение будет поддерживать режим разделенного экрана.

**Альтернативный способ:**

Вы также можете запретить переворот экрана в файле `AndroidManifest.xml` для Android и в файле `Info.plist` для iOS.

**AndroidManifest.xml:**

```xml
<activity android:name=".MainActivity"
          android:screenOrientation="portrait">
</activity>
```

**Info.plist:**

```xml
<key>UISupportedInterfaceOrientations</key>
<array>
    <string>UIInterfaceOrientationPortrait</string>
</array>
```

**Примечание:**

* Эти методы запретят переворот экрана для всех устройств.
* Если вам нужно разрешить переворот экрана для некоторых устройств, вы можете использовать условные операторы или логику в коде.


Чтобы запретить все ориентации, кроме портретной, в приложении Flutter для iOS, вам нужно внести изменения в файл `Info.plist` и, возможно, в настройки вашего проекта. Вот шаги, которые вам нужно выполнить:

1. **Откройте файл `Info.plist`:**
   Перейдите в папку `ios/Runner` вашего Flutter проекта и откройте файл `Info.plist`.

2. **Настройте `UISupportedInterfaceOrientations`:**
   Вам нужно будет указать только портретную ориентацию. Найдите ключ `UISupportedInterfaceOrientations` и убедитесь, что он выглядит следующим образом:

   ```xml
   <key>UISupportedInterfaceOrientations</key>
   <array>
       <string>UIInterfaceOrientationPortrait</string>
   </array>
   ```

   Однако, если ваше приложение нацелено на iPad, вы можете столкнуться с ошибкой, которая требует указания всех ориентаций для поддержки многозадачности. Для того чтобы избежать этой ошибки, вам нужно также указать другие ориентации, но при этом в коде вы можете ограничить их использование.

3. **Обработайте ограничение ориентаций в коде:**
   Чтобы фактически запретить использование других ориентаций во время выполнения, вы можете переопределить метод в вашем `AppDelegate.swift`. Откройте файл `AppDelegate.swift` в папке `ios/Runner` и добавьте следующий код:

   ```swift
   import UIKit
   import Flutter

   @UIApplicationMain
   class AppDelegate: FlutterAppDelegate {
       override func application(
           _ application: UIApplication,
           didFinishLaunchingWithOptions launchOptions: [NSObject: Any]?
       ) -> Bool {
           GeneratedPluginRegistrant.register(with: self)

           // Убедитесь, что приложение поддерживает только портретную ориентацию
           let orientationLock = UIInterfaceOrientationMask.portrait
           UIDevice.current.setValue(orientationLock.rawValue, forKey: "orientation")

           return true
       }

       override var supportedInterfaceOrientations: UIInterfaceOrientationMask {
           return .portrait
       }
   }
   ```

4. **Проверьте настройки проекта:**
   Убедитесь, что ваш проект настроен для поддержки iPhone и iPad. Если ваше приложение должно подд

ерживать iPad, то в `Info.plist` вам нужно указать все ориентации, но в `AppDelegate.swift` вы можете настроить приложение так, чтобы оно использовало только портретную ориентацию.

5. **Сборка и тестирование:**
   После внесения этих изменений соберите и протестируйте приложение на устройстве или в симуляторе, чтобы убедиться, что оно работает только в портретной ориентации.
