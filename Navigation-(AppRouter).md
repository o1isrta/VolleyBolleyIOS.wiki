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

## 📎 Связанные компоненты

* [[UserSessionService]]
* [[Onboarding Module]]
* [[Auth Module]]
* [[MainAppRouter]]
* [[Dependency Injection]]