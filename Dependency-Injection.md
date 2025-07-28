# Dependency Injection (DI)

Dependency Injection (внедрение зависимостей) — это подход к проектированию, при котором зависимости объекта (например, сервисы или менеджеры) передаются ему извне, а не создаются внутри него. Это повышает модульность, упрощает тестирование и делает код более гибким.

В проекте используется [Swinject](https://github.com/Swinject/Swinject) — легковесный и гибкий фреймворк для внедрения зависимостей в iOS.

## Архитектура DI в проекте

* Все зависимости регистрируются в контейнере `DIContainer`, с помощью `Assembler`.
* Входная точка — `SceneDelegate`, который инициализирует контейнер и запускает AppRouter.
* Каждый модуль (фича) имеет свой собственный `Assembly`, где происходит регистрация всех компонентов.
* DI используется во всех частях архитектуры: сервисах, репозиториях, роутерах, презентерах.

## DIContainer

`DIContainer` — это основной класс, через который проект управляет всеми зависимостями.

Он использует Assembler из Swinject и инициализирует все зависимости сразу при запуске приложения. Таким образом, любой компонент может получить нужные сервисы через resolver.

```swift
final class DIContainer {
    static var shared: DIContainer
    static func initialize(window: UIWindow)
}
```

Как использовать:
```swift
let resolver = DIContainer.shared.resolver
```

Прежде чем использовать зависимости, нужно один раз вызвать DIContainer.initialize(window:) внутри SceneDelegate. Это настраивает всё приложение.

## AppAssembly

`AppAssembly` — это один из DI-модулей, отвечающий за регистрацию корневого `AppRouter`, который управляет запуском основного пользовательского потока (Onboarding/Auth/Main).

Он используется в `DIContainer.initialize(window:)`, где передаётся текущий UIWindow.

### Назначение

* Регистрирует `AppRouter`
* Передаёт UIWindow в инициализаторы зависимостей, которым он нужен
* Связывает корневые зависимости приложения

## SharedServicesAssembly

Регистрирует базовые сервисы:

* `SettingsStorageProtocol` → `UserDefaultsStorage`
* `UserSessionServiceProtocol` → `DefaultUserSessionService`

```swift
container.register(SettingsStorageProtocol.self) { _ in UserDefaultsStorage() }
container.register(UserSessionServiceProtocol.self) { ... }
```

## MediaServicesAssembly

Регистрирует медиа сервисы, kingfisher

## Другие сборки

Каждая фича/модуль имеет свой `Assembly`, например:

* `OnboardingAssembly`
* `AuthAssembly`
* `MainAssembly`
* `HomeAssembly`
* `MyGamesAssembly`
* `ProfileAssembly`

Они регистрируются внутри DIContainer:

```swift
assembler = Assembler([
    SharedServicesAssembly(),
    NetworkAssembly(),
    MediaServicesAssembly(),
    AppAssembly(window: window),
    OnboardingAssembly(),
    ...
])
```

## TL;DR

* Используем Swinject + Assembler
* Все зависимости регистрируются через Assembly
* Синглтон DIContainer управляет зависимостями
* Входная точка — SceneDelegate, где стартует AppRouter

## 📎 Связанные компоненты

* 🧭 [[Navigation (AppRouter)]]