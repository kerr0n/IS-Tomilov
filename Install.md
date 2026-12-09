# Инструкция по установке и запуску

## Технические требования

- .NET 10 SDK
- Git
- Средства разработки C++ (для Native AOT)

Все команды выполняются из корневой папки репозитория.

## Развёртывание проекта

```powershell
git clone https://github.com/kerr0n/IS-Tomilov.git
cd IS-Tomilov
dotnet restore lab/lab.slnx
```

## Компиляция приложения

```powershell
dotnet build lab/lab/lab.csproj -c Release
```

## Запуск приложения

```powershell
dotnet run --project lab/lab/lab.csproj -c Release
```

## Запуск модульных тестов

```powershell
dotnet test lab/TemperatureTests/TemperatureTests.csproj
```

## Подключение pre-commit

```powershell
git config core.hooksPath .githooks
```

## Создание автономного приложения

Для запуска программы без установленного .NET необходимо
скомпилировать приложение с помощью Native AOT.

```powershell
dotnet publish lab/lab/lab.csproj -c Release -r win-x64 -p:PublishAot=true -p:OptimizationPreference=Size -o publish/win-x64
```

Готовое приложение находится в папке `publish/win-x64/`.

Для запуска необходимо открыть файл `lab.exe`.