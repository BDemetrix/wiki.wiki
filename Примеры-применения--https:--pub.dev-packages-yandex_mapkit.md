Для определения координат и последующего определения адреса по координатам с использованием пакета `yandex_mapkit` в Flutter, вам потребуется выполнить несколько шагов. Вот подробное руководство:

**1. Установка пакета `yandex_mapkit`:**

   Сначала добавьте зависимость `yandex_mapkit` в ваш файл `pubspec.yaml`:

   ```yaml
   dependencies:
     yandex_mapkit: ^3.0.0  # Используйте актуальную версию
   ```

   Затем выполните `flutter pub get` в терминале, чтобы установить пакет.

**2. Настройка платформы:**

   `yandex_mapkit` требует настройки для каждой платформы (Android и iOS). Следуйте инструкциям на странице пакета:

   *   **Android:**
        1.  Добавьте ключ API в `AndroidManifest.xml`:
            ```xml
            <manifest>
                <application>
                    <meta-data
                        android:name="com.yandex.mapkit.API_KEY"
                        android:value="YOUR_API_KEY"/>
                </application>
            </manifest>
            ```
        2.  Замените `YOUR_API_KEY` на ваш API-ключ Яндекс.Карт (получить его можно на сайте разработчиков Яндекса).
   *   **iOS:**
        1.  Добавьте ключ API в `Info.plist`:
            ```xml
            <key>YMKMapKitApiKey</key>
            <string>YOUR_API_KEY</string>
            ```
        2.  Замените `YOUR_API_KEY` на ваш API-ключ Яндекс.Карт.

**3. Получение координат:**

   Есть несколько способов получить координаты:

   *   **Геолокация пользователя (текущее местоположение):**
        Используйте пакет `geolocator` (или аналогичный) для получения текущих координат пользователя. Сначала добавьте `geolocator` в `pubspec.yaml`:
        ```yaml
        dependencies:
          geolocator: ^9.0.2  # Используйте актуальную версию
        ```
        Затем выполните `flutter pub get`.
        Пример использования `geolocator`:

        ```dart
        import 'package:geolocator/geolocator.dart';

        Future<Position> _getCurrentLocation() async {
          bool serviceEnabled;
          LocationPermission permission;

          // Проверяем, включены ли службы геолокации
          serviceEnabled = await Geolocator.isLocationServiceEnabled();
          if (!serviceEnabled) {
            return Future.error('Location services are disabled.');
          }

          // Проверяем разрешения
          permission = await Geolocator.checkPermission();
          if (permission == LocationPermission.denied) {
            permission = await Geolocator.requestPermission();
            if (permission == LocationPermission.denied) {
              return Future.error('Location permissions are denied');
            }
          }

          if (permission == LocationPermission.deniedForever) {
            return Future.error(
                'Location permissions are permanently denied, we cannot request permissions.');
          }

          // Получаем текущую позицию
          return await Geolocator.getCurrentPosition();
        }

        // ...

        Position position = await _getCurrentLocation();
        print(position); // Выводит объект Position с широтой, долготой и другими данными.
        ```

   *   **Выбор точки на карте:**
        Используйте виджет `YandexMap` из `yandex_mapkit` и обработчик `onMapTap` для получения координат точки, на которую нажал пользователь:

        ```dart
        import 'package:flutter/material.dart';
        import 'package:yandex_mapkit/yandex_mapkit.dart';

        class MapScreen extends StatefulWidget {
          @override
          _MapScreenState createState() => _MapScreenState();
        }

        class _MapScreenState extends State<MapScreen> {
          Point? _selectedPoint;

          @override
          Widget build(BuildContext context) {
            return Scaffold(
              appBar: AppBar(
                title: Text('Yandex Map Example'),
              ),
              body: YandexMap(
                onMapTap: (Point point) {
                  setState(() {
                    _selectedPoint = point;
                  });
                  print('Выбрана точка: ${point.latitude}, ${point.longitude}');
                },
              ),
              bottomSheet: _selectedPoint != null
                  ? Container(
                      padding: EdgeInsets.all(16.0),
                      child: Text(
                          'Выбрана точка: ${_selectedPoint!.latitude}, ${_selectedPoint!.longitude}'),
                    )
                  : null,
            );
          }
        }
        ```

**4. Определение адреса по координатам (Реверсивное геокодирование):**

   Используйте класс `YandexSearch` из `yandex_mapkit` для выполнения реверсивного геокодирования. Вам потребуется экземпляр `Point` (с широтой и долготой):

   ```dart
   import 'package:yandex_mapkit/yandex_mapkit.dart';

   Future<String?> _getAddressFromCoordinates(Point point) async {
     try {
       final result = await YandexSearch.searchByPoint(
         point: point,
         searchOptions: SearchOptions(
           searchType: SearchType.geo,
           suggestType: SuggestType.geo,
         ),
       ).result;

       if (result.isNotEmpty && result.first.name != null) {
         return result.first.name; // Возвращает название объекта (адрес, название места и т.д.)
       } else {
         return "Адрес не найден";
       }
     } catch (e) {
       print('Ошибка при получении адреса: $e');
       return null; // Или обработайте ошибку как вам нужно
     }
   }

   // Пример использования
   void main() async {
     WidgetsFlutterBinding.ensureInitialized(); // Необходимо для асинхронных операций до запуска приложения
     final point = Point(latitude: 55.7558, longitude: 37.6173); // Пример: Москва
     final address = await _getAddressFromCoordinates(point);
     print('Адрес: $address'); // Выводит полученный адрес или "Адрес не найден"
   }
   ```

**Объединение всего вместе (полный пример):**

```dart
import 'package:flutter/material.dart';
import 'package:yandex_mapkit/yandex_mapkit.dart';
import 'package:geolocator/geolocator.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized(); // Важно для работы платформенных каналов
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Yandex Map Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: MapScreen(),
    );
  }
}


class MapScreen extends StatefulWidget {
  @override
  _MapScreenState createState() => _MapScreenState();
}

class _MapScreenState extends State<MapScreen> {
  Point? _selectedPoint;
  String? _address;
  YandexMapController? controller;

  Future<Position> _getCurrentLocation() async {
    bool serviceEnabled;
    LocationPermission permission;

    serviceEnabled = await Geolocator.isLocationServiceEnabled();
    if (!serviceEnabled) {
      return Future.error('Location services are disabled.');
    }

    permission = await Geolocator.checkPermission();
    if (permission == LocationPermission.denied) {
      permission = await Geolocator.requestPermission();
      if (permission == LocationPermission.denied) {
        return Future.error('Location permissions are denied');
      }
    }

    if (permission == LocationPermission.deniedForever) {
      return Future.error(
          'Location permissions are permanently denied, we cannot request permissions.');
    }

    return await Geolocator.getCurrentPosition();
  }


  Future<String?> _getAddressFromCoordinates(Point point) async {
    try {
      final result = await YandexSearch.searchByPoint(
        point: point,
        searchOptions: SearchOptions(
          searchType: SearchType.geo,
          suggestType: SuggestType.geo,
        ),
      ).result;

      if (result.isNotEmpty && result.first.name != null) {
        return result.first.name;
      } else {
        return "Адрес не найден";
      }
    } catch (e) {
      print('Ошибка при получении адреса: $e');
      return "Ошибка при определении адреса";
    }
  }

  void _moveToCurrentLocation() async {
    try {
      Position position = await _getCurrentLocation();
      setState(() {
        _selectedPoint = Point(latitude: position.latitude, longitude: position.longitude);
      });

      // Перемещаем камеру карты к текущей позиции
      if (controller != null) {
          await controller!.moveCamera(
            CameraUpdate.newCameraPosition(
              CameraPosition(target: _selectedPoint!, zoom: 15),
            ),
            animation: MapAnimation(type: MapAnimationType.smooth, duration: 1.0),
          );

          // Получаем и отображаем адрес
          String? address = await _getAddressFromCoordinates(_selectedPoint!);
          setState(() {
            _address = address;
          });
      } else {
          print("Map controller is not initialized yet.");
      }
    } catch (e) {
      print("Ошибка при получении местоположения: $e");
    }
  }


  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Yandex Map Demo'),
        actions: [
          IconButton(
            icon: Icon(Icons.my_location),
            onPressed: _moveToCurrentLocation,
          ),
        ],
      ),
      body: YandexMap(
        onMapCreated: (YandexMapController yandexMapController) {
          controller = yandexMapController;
        },
        onMapTap: (Point point) async {
          String? address = await _getAddressFromCoordinates(point);
          setState(() {
            _selectedPoint = point;
            _address = address;
          });
        },
      ),
      bottomSheet: _selectedPoint != null
          ? Container(
              padding: EdgeInsets.all(16.0),
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text('Координаты: ${_selectedPoint!.latitude}, ${_selectedPoint!.longitude}'),
                  Text('Адрес: ${_address ?? "Определение адреса..."}'),
                ],
              ),
            )
          : null,
    );
  }
}
```

**Пояснения к полному примеру:**

1.  **Зависимости:** Убедитесь, что у вас установлены `yandex_mapkit` и `geolocator` в `pubspec.yaml`.
2.  **Ключ API:** Не забудьте вставить ваш API-ключ Яндекс.Карт в `AndroidManifest.xml` (для Android) и `Info.plist` (для iOS).
3.  **Разрешения:** Пакет `geolocator` требует запроса разрешений на геолокацию у пользователя.  Обработайте ситуации, когда разрешения не предоставлены.
4.  **`YandexMap`:** Этот виджет отображает карту.
5.  **`onMapCreated`:**  Этот коллбэк вызывается после создания карты и возвращает `YandexMapController`, который используется для управления картой (например, для перемещения камеры).
6.  **`onMapTap`:** Этот коллбэк вызывается при нажатии на карту и предоставляет координаты точки нажатия.
7.  **`_getAddressFromCoordinates`:** Эта функция выполняет реверсивное геокодирование для получения адреса по координатам.
8.  **`_getCurrentLocation`:** Эта функция использует `geolocator` для получения текущего местоположения пользователя.
9.  **`_moveToCurrentLocation`**:  Эта функция использует `_getCurrentLocation` для получения текущей позиции пользователя и перемещает камеру карты к этой позиции. Также она получает адрес текущей позиции и отображает его.
10. **Интерфейс:**  При нажатии на карту (или при нажатии на кнопку "Мое местоположение"), координаты и адрес выбранной точки отображаются в `bottomSheet`.

Этот пример предоставляет базовую структуру.  В реальном приложении вам, возможно, потребуется добавить обработку ошибок, индикаторы загрузки, более сложные UI элементы и другие функции.