# DIContainer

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