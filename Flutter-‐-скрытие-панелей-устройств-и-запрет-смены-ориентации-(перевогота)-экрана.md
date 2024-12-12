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