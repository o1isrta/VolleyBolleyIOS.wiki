# Архитектура проекта

VolleyBolley использует архитектуру VIPER + DI + Moya.

## Основные слои

- `App/` – запуск, DI контейнер, AppRouter
- `Modules/Feature` – VIPER-модули
- `Domain/` – бизнес-логика (Use Cases, Entities)
- `Infrastructure/` – сеть, хранилище
