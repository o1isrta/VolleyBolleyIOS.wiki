# 🧩 Feature Modules

Проект разделён на независимые модули-фичи, оформленные по архитектуре **VIPER**, с внедрением зависимостей через **Swinject**. Все модули расположены в каталоге `Modules/` и делятся на два типа:

---

## 📱 1. Встроенные модули (Tab Bar)

Эти модули интегрированы в **кастомный TabBarController** и используют **кастомный NavigationBar**, при этом в фоне работает `UINavigationController`, скрытый от пользователя.

### Модули:
- `Home`
- `MyGames`
- `Profile`

### Особенности:
- Встроены в `MainTabBarController`
- Навигация осуществляется через `AppRouter`, но с учётом tab-селекции
- Имеют скрытую навигацию, но полноценный navigation stack (например, `pushViewController` работает)
- Используют общий кастомный `NavigationBarView`

```swift
final class HomeRouter: HomeRouterProtocol {
    func navigateToDetails(...) {
        navigationController?.pushViewController(...)
    }
}
```

## 📱 2. Самостоятельные модули

Модули, отдельные от **основной вкладочной структуры**. Используются для сценариев авторизации, онбординга и начальной инициализации.

### Модули:
- `Onboarding`
- `Auth`

### Особенности:
- Запускаются вне TabBarController
- Не используют кастомный NavigationBar
- Управляют UINavigationController напрямую
- После завершения переходят в основной стек (AppRouter.switchToMain())

```swift
final class AuthRouter {
    func showLoginScreen() {
        navigationController.pushViewController(LoginViewController(), animated: true)
    }

    func finishAuthFlow() {
        AppRouter.shared.switchToMain()
    }
}
```

## 🧱 Структура модуля

Каждый модуль состоит из следующих компонентов:

```markdown
Modules/
└── FeatureName/
    ├── Entity/
    ├── View/
    ├── Interactor/
    ├── Presenter/
    ├── Router/
    └── DI/
```

### Пример — `Modules/Home/`

Папка | Назначение
-- | --
Entity | Чистые модели (если не используются domain-модели)
View | UIViewController, ViewModel, ViewEvent, ViewState
Interactor | Логика и use cases
Presenter | Презентация и связь между View ↔ Interactor
Router | Навигация, переходы
DI | Swinject Assembly

## 🔁 Шаблон нового модуля

Чтобы создать новую фичу:
1. Создай структуру в Modules/NewFeature
2. Реализуй VIPER-компоненты
3. Добавь ассембли в DI:
```swift
final class NewFeatureAssembly: Assembly {
    func assemble(container: Container) {
        container.register(...) { _ in ... }
    }
}
```
4. Зарегистрируй в AppDIContainer
5. Добавь переход в AppRouter или соответствующий Router

## 🧪 Тестирование

* Для каждой фичи можно создать Modules/FeatureName/Tests/
* Для Presenter, Interactor, Router используйте Unit-тесты
* Для View можно применять Snapshot тесты

## 🔗 См. также

* [[Architecture Overview]]
* [[Dependency Injection]]
* [[Navigation (AppRouter)]]

