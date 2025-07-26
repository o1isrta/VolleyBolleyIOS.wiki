# Dependency Injection (DI)

В проекте используется библиотека [Swinject](https://github.com/Swinject/Swinject) для внедрения зависимостей (Dependency Injection).

## DIContainer

DIContainer — это синглтон, который инкапсулирует сборку зависимостей с помощью Assembler.

```
final class DIContainer {
    static var shared: DIContainer
    static func initialize(window: UIWindow)
}
```

Использование:

```let resolver = DIContainer.shared.resolver```

❗ Перед использованием нужно вызвать

```DIContainer.initialize(window:) в SceneDelegate.```

## SceneDelegate

`func scene(_ scene: UIScene, ...)`

Внутри SceneDelegate происходит:

* Инициализация DIContainer
* Резолвинг и запуск AppRouter

## AppAssembly

AppAssembly регистрирует главный роутер приложения:

`container.register(AppRouter.self) { resolver in ... }`

## SharedServicesAssembly

Регистрирует базовые сервисы:

* `SettingsStorageProtocol` → `UserDefaultsStorage`
* `UserSessionServiceProtocol` → `DefaultUserSessionService`

```
container.register(SettingsStorageProtocol.self) { _ in UserDefaultsStorage() }
container.register(UserSessionServiceProtocol.self) { ... }
```

## NetworkAssembly

* `MoyaProvider<UsersAPI>` с логгером и stub-конфигурацией
* `UsersServiceProtocol` → `UsersService`
* `UsersRepositoryProtocol` → `UsersRepository`

## MediaServicesAssembly

```
container.register(ImageLoadingServiceProtocol.self) { _ in
    KingfisherImageLoadingService()
}
```

## Другие сборки

Каждая фича/модуль имеет свой Assembly, например:

* `OnboardingAssembly`
* `AuthAssembly`
* `MainAssembly`
* `HomeAssembly`
* `MyGamesAssembly`
* `ProfileAssembly`

Они регистрируются внутри `DIContainer`:

```
assembler = Assembler([
    SharedServicesAssembly(),
    NetworkAssembly(),
    MediaServicesAssembly(),
    AppAssembly(window: window),
    OnboardingAssembly(),
    ...
])
```

## AppRouter

`AppRouter` запускает нужный flow в зависимости от состояния сессии:

```
func start() {
    if !userSessionService.isOnboardingShown {
        showOnboarding()
    } else if !userSessionService.isAuthorized {
        showAuth()
    } else {
        showMainApp()
    }
}
```

Каждый flow (Onboarding/Auth/Main) реализован через отдельные роутеры, резолвится через DI.

## TL;DR

* Используем Swinject + Assembler
* Все зависимости регистрируются через Assembly
* Синглтон DIContainer управляет зависимостями
* Входная точка — SceneDelegate, где стартует AppRouter