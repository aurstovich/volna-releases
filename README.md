# Волна — установщики

Готовые установщики локального музыкального плеера **«Волна»** для Windows и Android.

В этом репозитории **нет исходного кода приложения** — только страница загрузки, README и установщики в разделе [Releases](../../releases). Исходники, документация и старые релизы живут в основном репозитории [aurstovich/volna](https://github.com/aurstovich/volna).

**Страница загрузки:** https://aurstovich.github.io/volna-releases/

## Скачать

| Платформа | Файл | Размер | Ссылка |
| --- | --- | --- | --- |
| **Windows 10/11 x64** | `Volna-Setup-1.1.0.exe` | 116,8 МБ | **[⬇ Скачать установщик](https://github.com/aurstovich/volna-releases/releases/latest/download/Volna-Setup-1.1.0.exe)** |
| **Android 13+** (прототип) | `Volna-Android-1.2.0.apk` | 15,1 МБ | **[⬇ Скачать APK](https://github.com/aurstovich/volna-releases/releases/latest/download/Volna-Android-1.2.0.apk)** |

Ссылки `latest/download` всегда ведут на актуальные файлы из последнего релиза. Архив прошлых версий — в разделе [Releases](../../releases).

## Windows

1. Скачайте `Volna-Setup-1.1.0.exe`.
2. Запустите установщик — он ставится для текущего пользователя, права администратора не нужны.
3. Установщик не подписан сертификатом, поэтому SmartScreen при первом запуске может показать «Неизвестный издатель»: нажмите **«Подробнее» → «Всё равно запустить»**.

Поддерживается Windows 10/11 x64. При первом запуске плеер ищет папку `Music` рядом с приложением или стандартную системную папку «Музыка»; другие папки добавляются в **Настройки → Музыкальные папки**.

## Android

1. Скачайте `Volna-Android-1.2.0.apk`.
2. Разрешите установку из неизвестного источника и установите APK.
3. При первом запуске разрешите доступ к музыке ко всей памяти **или** нажмите «Выбрать папки вручную» и укажите папки через системный выбор Android — в этом режиме разрешение на всю медиатеку не нужно.

Минимальная версия — Android 13 (API 33). APK подписан самодельным постоянным ключом (обновления ставятся поверх). Подробности, скриншоты и ограничения прототипа — в [docs/ANDROID.md](https://github.com/aurstovich/volna/blob/android/docs/ANDROID.md).

## Контрольные суммы SHA-256

| Файл | SHA-256 |
| --- | --- |
| `Volna-Setup-1.1.0.exe` | `a89dd1334ce97906f286d80babeb7ad45e93638a4c7cfb4b8834c4f8f912894e` |
| `Volna-Android-1.2.0.apk` | `b5fad6f3bf36122689cecf808eb0e45a37b7d5b25f4a53c70e02134c077b1895` |

Проверить файл в PowerShell:

```powershell
Get-FileHash .\Volna-Setup-1.1.0.exe -Algorithm SHA256
Get-FileHash .\Volna-Android-1.2.0.apk -Algorithm SHA256
```

## Исходники и документация

- Основной репозиторий: https://github.com/aurstovich/volna
- Android-документация: https://github.com/aurstovich/volna/blob/android/docs/ANDROID.md
- Лицензия: [MIT](https://github.com/aurstovich/volna/blob/main/LICENSE)

## Обновление установщиков (для сопровождающего)

1. Создайте новый релиз с датой в теге (например, `2026.12.28`) и загрузите в него актуальные установщики.
2. Обновите версии, ссылки `latest/download/<файл>`, размеры и SHA-256 в `README.md` и `index.html`.
3. Закоммитьте изменения в `main` — страница на GitHub Pages обновится автоматически.
