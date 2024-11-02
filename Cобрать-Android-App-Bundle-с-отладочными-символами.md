### 1. Настройка build.gradle.kts

Откройте файл `build.gradle.kts`, который находится в `android/app/` вашего Flutter проекта. Вам нужно добавить или изменить настройки для уровня отладочных символов в разделе `buildTypes`. Вот как это должно выглядеть:

```kotlin
android {
    ...
    buildTypes {
        release {
            ndk.debugSymbolLevel = 'full' //  Possible values are 'full', 'symbol_table', 'none'
            ...
        }
    }
}
```

### 2. Сборка App Bundle

Теперь вы можете собрать App Bundle с отладочными символами, используя следующую команду в терминале:

```bash
flutter build appbundle --obfuscate --split-debug-info=debug_symbols
```

Эта команда создаст App Bundle и сохранит отладочные символы в папке `debug_symbols` в корне вашего проекта Flutter.

### 3. Получение файла с отладочными символами

После того как сборка завершится, вам нужно будет найти файл с отладочными символами. Если вы используете Android App Bundle, символы будут автоматически включены в бандл, если вы настроили `build.gradle.kts`, как описано выше.

Для APK, вы сможете найти файл с отладочными символами в следующем каталоге:

```
android/app/build/outputs/native-debug-symbols/release/native-debug-symbols.zip
```

### 4. Загружайте символы в Google Play Console

После того как вы соберете ваш проект и получите файл с отладочными символами, вы можете загрузить его в Google Play Console, чтобы упростить процесс символизации стека.

### Замечания

- [Убедитесь](https://github.com/BDemetrix/wiki/wiki/%D0%A3%D0%B7%D0%BD%D0%B0%D1%82%D1%8C-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8E-Android-Gradle-Plugin-(AGP)-%D0%B2-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B5-Flutter), что версия Android Gradle Plugin в вашем проекте — 4.1 или выше.
- Следует [убедиться](https://github.com/BDemetrix/wiki/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-Android-NDK-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-Android-Studio), что вы используете правильную версию NDK (Native Development Kit) в своем проекте Flutter на Android
- Если размер файла отладочных символов превышает 300 МБ, рекомендуется использовать уровень `SYMBOL_TABLE`, чтобы уменьшить размер.

Следуя этим шагам, вы сможете собрать ваш Flutter проект в виде App Bundle с отладочными символами и получить соответствующий файл.