# Persistence Services

Сервисы этого уровня отвечают за долговременное хранение пользовательских данных и настроек приложения. На данный момент реализовано хранилище через `UserDefaults`, но можно расширить реализацию до Keychain, SQLite или CoreData.

## UserSessionService

UserSessionService отвечает за хранение и предоставление информации о состоянии пользовательской сессии — прошёл ли пользователь онбординг и авторизован ли он.

В проекте используется реализация через протокол `UserSessionServiceProtocol`, с конкретной реализацией `DefaultUserSessionService`, использующей `SettingsStorageProtocol` для хранения данных (например, через `UserDefaults`).

### Тестирование

Для юнит-тестов можно использовать мок-реализацию SettingsStorageProtocol, чтобы изолировать поведение DefaultUserSessionService:

```swift
final class MockSettingsStorage: SettingsStorageProtocol {
    private var storage: [String: Bool] = [:]

    func bool(forKey: String) -> Bool {
        storage[forKey] ?? false
    }

    func set(_ value: Bool, forKey: String) {
        storage[forKey] = value
    }
}
```

`UserSessionService` — простой, но важный сервис, который определяет с какого экрана начнется приложение для пользователя.

## Расширение

В будущем можно добавить:

* Хранение строк/чисел/дат.
* Разделение на SecureStorage (например, через Keychain).
* Миграции настроек при смене версий приложения.