# Инструкция по установке и запуску

## Технические требования

- .NET 10 SDK
- Git
- Средства разработки C++ (для Native AOT)

Все команды выполняются из корневой папки репозитория.

## Запуск готового релиза

1. Перейдите в раздел Releases на GitHub.
2. Скачайте файл lab.exe из раздела Assets.
3. Запустите скачанный файл.

Приложение предназначено для Windows x64.
Установка .NET не требуется.

## Развёртывание проекта

```powershell
git clone https://github.com/kerr0n/IS-Tomilov.git
cd IS-Tomilov
dotnet restore lab/lab.slnx
```

## Запуск модульных тестов

```powershell
dotnet test lab/TemperatureTests/TemperatureTests.csproj
```

## Подключение pre-commit

```powershell
git config core.hooksPath .githooks
```