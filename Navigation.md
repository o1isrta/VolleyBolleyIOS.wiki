# 🧭 AppRouter

`AppRouter` — это главный объект маршрутизации, отвечающий за определение стартового экрана приложения и переключение между ключевыми состояниями:

- 📘 Онбординг (`Onboarding`)
- 🔐 Авторизация (`Auth`)
- 🏠 Основное приложение (`MainApp`)

---

## 🎯 Цели и обязанности

- Управляет `UIWindow` и устанавливает `rootViewController`
- Координирует переключение между:
  - `OnboardingRouter`
  - `AuthRouter`
  - `MainAppRouter`
- Использует `UserSessionService` для определения текущего состояния пользователя
- Разруливает flow при завершении онбординга или успешной авторизации

---

## 🧩 DI и зависимости

`AppRouter` создаётся с помощью `Swinject` и требует три зависимости:

```swift
init(
    window: UIWindow,
    userSessionService: UserSessionServiceProtocol,
    resolver: Resolver
)
```

* window: Главное окно приложения
* userSessionService: Хранит информацию о статусе пользователя
* resolver: Контейнер зависимостей для получения фичевых роутеров

## 🔁 Алгоритм запуска

```swift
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

### 🔹 1. Онбординг (`showOnboarding()`)

* Разрешает `OnboardingRouterProtocol`
* Устанавливает `onFinish`, который:
  * помечает onboarding как завершённый
  * вызывает повторный `start()`
```swift
router.onFinish = { [weak self] in
    self?.userSessionService.markOnboardingAsShown()
    self?.start()
}
```

### 🔹 2. Авторизация (`showAuth()`)

* Разрешает `AuthRouterProtocol`
* Устанавливает onLoginSuccess, который:
  * помечает пользователя как авторизованного
  * вызывает повторный `start()`
```swift
router.onFinish = { [weak self] in
    self?.userSessionService.markOnboardingAsShown()
    self?.start()
}
```

### 🔹 3. Основное приложение (`showMainApp()`)

* Разрешает MainAppRouterProtocol
* Устанавливает rootViewController на главный таббар

## 🧼 Очистка после перехода

* При входе в основное приложение:
  * `authRouter` и `onboardingRouter` обнуляются
  * `window.makeKeyAndVisible()` вызывается, чтобы окно стало активным

## 🧪 Тестирование

Ты можешь мокать `UserSessionServiceProtocol` и `Resolver`, чтобы тестировать сценарии:

* Новый пользователь → показывает онбординг
* После онбординга → авторизация
* После авторизации → основное приложение

# MainAppRouter

MainAppRouter — это корневой маршрутизатор приложения, отвечающий за инициализацию и отображение главного интерфейса приложения на основе UITabBarController.

Он управляет созданием всех вкладок (таких как Home, Games, Profile) и внедряет их зависимости через Swinject.

## Зависимости

* Используется Resolver из Swinject, чтобы разрешить зависимости контроллеров: `HomeViewController`, `MyGamesViewController`, `ProfileViewController`.
* Каждая вкладка оборачивается в `UINavigationController`.

# Feature Routers

Это маршрутизаторы, отвечающие за навигацию внутри конкретных фич-модулей. В архитектуре VIPER они инкапсулируют переходы между экранами фичи, работу с UINavigationController, а также определяют точки входа в модуль.

## Зачем нужны фичевые роутеры
* **Изоляция навигации**: логика переходов находится внутри модуля и не распространяется наружу.
* **Тестируемость**: можно подменять роутеры моками в тестах.
* **DI-френдли**: роутеры создаются через Swinject и получают зависимости через конструктор.

# 📎 Связанные компоненты

* [[Persistence Services]]
* [[Dependency Injection]]