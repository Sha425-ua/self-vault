# План тестирования self-vault

Задание после курса JUnit 5 + Mockito (после урока 20). Подробный README с acceptance criteria и заходами по часу будет написан, когда курс Mockito будет пройден. Здесь зафиксирован план и то, что найдено при первом осмотре кода.

## Текущее состояние (14.12.2026)

* Модули: `vault-crypto`, `vault-domain`, `vault-client`, `vault-cli`, `vault-server` (Spring Boot), `vault-desktop` (Kotlin, Compose).
* Тестов 9 классов: JUnit 5 + Mockito (`@Mock`, `@InjectMocks`, `ArgumentCaptor`, `mockStatic`, `verify`).
* `vault-client` (8 тестов) и `vault-cli` (12 тестов) проходят.
* Стиль тестов до курса: `assertEquals` вместо AssertJ, почти нет `@DisplayName` и параметризованных тестов.

## Что не покрыто

* `CredentialsValidator`, `TypeConverter`, `SecretDto` (builder, `destroy`, сериализация JSON туда и обратно).
* `AuthenticateService` целиком.
* `VaultApiClient`: `HttpClient` создаётся в конструкторе, подменить нечем.
* `ExceptionHandler`, контроллеры и репозитории сервера.

## Найдено при осмотре

* `AuthService` кладёт `authHash` в текст `AuthException`, а `ExceptionHandler` отдаёт этот текст клиенту в теле ответа 401. Сервер возвращает хеш и подтверждает, что пользователь существует. Тест на `ExceptionHandler` должен это поймать, после чего исправить сообщение.
* Остальные проблемы тесты должны найти сами. Это часть задания.

## Тикеты

| Тикет | Что делать | Уроки курса |
|---|---|---|
| VLT-0 | Подключить AssertJ и JaCoCo в Gradle Kotlin DSL. Настроить агент Mockito через `-javaagent` вместо флага `-XX:+EnableDynamicAgentLoading` | 15c, 16 |
| VLT-1 | Тесты для `CredentialsValidator`, `TypeConverter`, `SecretDto`, в основном параметризованные | 12, 13 |
| VLT-2 | Крипто: шифрование и расшифровка обратно, чужой ключ, подменённые данные, затирание массивов. Медленный Argon2 вынести под `@Tag("slow")` | 7, 9 |
| VLT-3 | `AuthenticateService` на моках, стиль BDD (`given` / `then`) | 16-20 |
| VLT-4 | Переписать существующие тесты в стиле курса: AssertJ, имена `method_When_Should`, `@DisplayName` | все |
| VLT-5 | `VaultApiClient`: рефакторинг под тестируемость (внедрить `HttpClient`), затем фейковый HTTP-сервер через своё расширение JUnit (как `FakeDatabase` из EXT-4) | 14-15, 19 |
| VLT-6 | Сервисы сервера: недостающие случаи, правильные типы исключений | 16-20 |
| Позже | Контроллеры (MockMvc) и репозитории (`@DataJpaTest`) | блок Spring |

## Порог покрытия

JaCoCo: около 80% строк для модулей без UI (`vault-crypto`, `vault-domain`, `vault-client`, `vault-cli`, `vault-server`). `vault-desktop` и `vault-android` не входят.
