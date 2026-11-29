# Установка FrameKit Free / Installing FrameKit Free

Публичный выпуск готовится. Когда установщик появится в официальном [GitHub Releases](https://github.com/enupulta/framekit-free/releases), используйте инструкцию и список совместимости из **того же выпуска**.

1. В Revit откройте «О программе». Сверьте номер сборки со [списком совместимости](COMPATIBILITY.md).
2. Скачайте Setup.exe и SHA256SUMS.txt. Откройте PowerShell в каталоге загрузки и сверьте результат `Get-FileHash .\FrameKit-Free-0.1.0-beta.1-Setup.exe -Algorithm SHA256` со строкой для этого файла.
3. Сохраните проект и закройте Revit. Запустите мастер, выберите язык и прочитайте лицензионное соглашение. При активной регистрации Full установка Free останавливается. Пользователи Full могут продолжить работу в установленной редакции.
4. Откройте копию проекта. На ленте FrameKit нажмите «Каркас», выберите стены и откройте эскиз стены или узла на плане.
5. Для обновления закройте Revit и запустите официальный мастер новой версии в том же режиме установки. Удалить установленную копию можно через «Параметры» → «Приложения» → «Установленные приложения» → FrameKit Free.

## English

The first public release is in preparation. Download Setup.exe and SHA256SUMS.txt from the [official release](https://github.com/enupulta/framekit-free/releases). Use the installation notes and [compatibility list](COMPATIBILITY.md) that accompany that release.

1. In Revit, open **About** and check the exact build number.
2. In the download directory, run `Get-FileHash .\FrameKit-Free-0.1.0-beta.1-Setup.exe -Algorithm SHA256` in PowerShell. Match the result to the entry for the same filename in SHA256SUMS.txt.
3. Save your project and close Revit. Start Setup, choose a language and read the license. Setup stops if Full is registered. Full users can continue using their existing installation.
4. Open a copy of a project. On the FrameKit ribbon, choose **Каркас**, select walls and open a wall or joint in plan.
5. To update, close Revit and run the new official installer in the same installation mode. To uninstall, open **Settings → Apps → Installed apps → FrameKit Free**.
