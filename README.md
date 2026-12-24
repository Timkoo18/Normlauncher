# MineLauncher

Собственный лаунчер Minecraft для Windows (C# WPF, .NET 5, без NuGet-пакетов).

## Запуск

- Готовый exe: `src\MineLauncher\bin\Release\net5.0-windows\MineLauncher.exe`
- Сборка из исходников: `dotnet build src\MineLauncher -c Release`
- Игровая папка: `%APPDATA%\.minecraft` (существующая), данные лаунчера — в `%APPDATA%\.minecraft\minelauncher\`.

## Что умеет (MVP)

- Вход через лицензию Microsoft: OAuth device code → Xbox (SISU) → Minecraft Services. Токены хранятся зашифрованными (DPAPI) в `accounts.json`.
- Создание сборок из релизов, снапшотов, старых версий и уже установленных версий (включая Forge, Fabric, NeoForge, Quilt с `inheritsFrom`).
- Загрузка недостающих файлов версии (json, библиотеки, нативы, ассеты, client jar, log config) и запуск игры с аргументами из `version.json`.
- Автоподбор Java (своя JRE в `minelauncher\java`, PrismLauncher, `JAVA_HOME`, реестр, Program Files) или автоскачивание JRE Mojang под нужную мажорную версию.
- Общие для всех сборок: папки `saves`, `resourcepacks`, `shaderpacks`, `screenshots`, `schematics`, `texturepacks` (junction-ссылки) и файлы `options.txt`, `optionsof.txt`, `optionsshaders.txt`, `servers.dat` (жёсткие ссылки + синхронизация до и после запуска).
- У каждой сборки свои `mods`, `config`, `logs`, `natives` в `minelauncher\instances\<id>\`.
- Лог игры пишется в `minelauncher\logs\<id>-latest.log` и показывается в окне лаунчера.
- Установка Fabric, Forge и NeoForge из мастера создания сборки.
- Браузер модов Modrinth и CurseForge с установкой файлов и обязательных зависимостей. Ключ CurseForge встроен в сборку; если он недоступен, работает упрощённый режим без ключа.
- Автообновление лаунчера через приватные GitHub Releases. Автопроверку при запуске можно отключить переключателем в «Настройках», там же есть кнопка «Проверить обновление».

## Ограничения

- Офлайн-режим не поддерживается.
- Открытие игры из чужой папки (`--gameDir`) не предусмотрено: используется `%APPDATA%\.minecraft`.

## Сборка релиза и загрузка на GitHub

Репозиторий: `Timkoo18/Normlauncher` (приватный). Лаунчер скачивает из последнего релиза архив `MineLauncher-<версия>.zip` и распаковывает его поверх своей папки (заменяются все файлы программы). Настройки и данные лежат в `%APPDATA%\.minecraft\minelauncher`, поэтому обновление их не трогает.

```powershell
# Только собрать архив (обновит версию в LauncherPaths.cs и MineLauncher.csproj, создаст dist\MineLauncher-1.0.0.zip)
powershell -NoProfile -ExecutionPolicy Bypass -File tools\Release.ps1 -Version 1.0.0 -SkipUpload

# Собрать, создать релиз v1.0.0 и загрузить в него архив
powershell -NoProfile -ExecutionPolicy Bypass -File tools\Release.ps1 -Version 1.0.0 -Notes "Первый релиз"

# Архив со встроенным .NET 5 (больше размером, запускается без установленного .NET)
powershell -NoProfile -ExecutionPolicy Bypass -File tools\Release.ps1 -Version 1.0.0 -SelfContained -SkipUpload
```

- По умолчанию архив framework-dependent (~0.4 МБ) и требует установленный .NET 5 Desktop Runtime; с `-SelfContained` .NET кладётся внутрь (~60–70 МБ).
- Скрипт использует токен GitHub из `-Token`, переменной окружения `GITHUB_TOKEN` или из `UpdateService.cs` (нужны права Contents: Read and write).
- Вручную: GitHub → репозиторий → Releases → Draft a new release → тег `v1.0.0` → прикрепить `dist\MineLauncher-1.0.0.zip` → Publish release.
- Для обновления версия тега должна быть больше `LauncherVersion` установленного лаунчера (например, `1.0.1`), иначе обновление не предложится.
- Для обычного запуска без релиза хватает файлов из `src\MineLauncher\bin\Release\net5.0-windows`. Источник для репозитория — `src`, `tools`, `README.md`, `.gitignore` (без `bin`, `obj`, `dist`).

## Инструменты разработчика

- `tools\AuthProbe` — консольная проверка входа (`dotnet run --project tools\AuthProbe -c Release -- device|login`).
- `tools\LauncherProbe\bin\Release\net5.0-windows\LauncherProbe.exe` — проверка установки/запуска версий (`install <id>`, `run <id> <сек>`, `shared`, `java`, `javadl <мажор>`).
