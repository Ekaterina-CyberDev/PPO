# 13. Низкоуровневое проектирование: диаграмма классов сервера приложения

[← README](README.md) · [← C3: компоненты](12-c3-components.md) · [Далее: диаграммы последовательности →](14-sequence-diagrams.md)

## 13.1. Назначение и границы диаграммы

В задании 12 сервер приложения был разделён на логические компоненты. Теперь один контейнер — **«Сервер приложения ИС»** — рассматривается на более низком уровне: показываются классы, интерфейсы, их основные атрибуты, методы и зависимости.

Диаграмма относится к проектируемой целевой архитектуре сервера, который предлагается добавить между рабочим приложением и PostgreSQL. Это не описание уже реализованных классов текущего Tkinter-прототипа.

Для внутренней организации выбрана структура с разделением на доменную модель, прикладные сервисы и адаптеры. При этом соблюдается принцип инверсии зависимостей: прикладная логика обращается к интерфейсам портов, а не зависит напрямую от конкретной СУБД или платёжного API.

## 13.2. Основные группы классов

| Группа | Классы | Назначение |
|---|---|---|
| Входной адаптер | BookingController | Принимает запросы рабочего приложения и вызывает прикладной сервис |
| Прикладная логика | BookingService, AvailabilityService | Координирует сценарий бронирования и проверяет доступность |
| Домен | Booking, Room, Period, Money, BookingStatus | Представляет предметные понятия и основные бизнес-ограничения |
| Порты | BookingRepository, RoomRepository | Определяют контракты доступа к данным, необходимые прикладной логике |
| Выходные адаптеры | PostgresBookingRepository, PostgresRoomRepository | Реализуют чтение и запись данных в PostgreSQL |

Платёжная интеграция остаётся отдельной функциональностью сервера из C3 и описана в ADR-003. В этой диаграмме фокус сделан на классовой структуре сценария бронирования, чтобы не перегружать её несвязанными деталями.

## 13.3. Диаграмма классов

```mermaid
classDiagram
    direction LR

    namespace Presentation {
        class BookingController {
            +createBooking(request) BookingResponse
            +cancelBooking(bookingId) void
            +getAvailability(period, guestsCount) List~Room~
        }
    }

    namespace Application {
        class BookingService {
            -bookingRepository: BookingRepository
            -availabilityService: AvailabilityService
            +createBooking(roomId, period, guestsCount, guestId) Booking
            +confirmBooking(bookingId) Booking
            +cancelBooking(bookingId) void
        }
        class AvailabilityService {
            -roomRepository: RoomRepository
            -bookingRepository: BookingRepository
            +findAvailableRooms(period, guestsCount) List~Room~
            +isRoomAvailable(roomId, period) Boolean
        }
    }

    namespace Domain {
        class Booking {
            +number: String
            +period: Period
            +guestsCount: Integer
            +cost: Money
            -status: BookingStatus
            +confirm() void
            +cancel() void
            +markNoShow() void
        }
        class Room {
            +number: String
            +capacity: Integer
            -status: RoomStatus
            +isAvailable(period) Boolean
        }
        class Period {
            +startDate: Date
            +endDate: Date
            +overlaps(other) Boolean
            +nightsCount() Integer
        }
        class Money {
            +amount: Decimal
            +currency: String
            +add(other) Money
        }
        class BookingStatus {
            <<enumeration>>
            NEW
            CONFIRMED
            CANCELLED
            CHECKED_IN
            COMPLETED
            NO_SHOW
        }
    }

    namespace Ports {
        class BookingRepository {
            <<interface>>
            +findById(bookingId) Booking
            +findOverlapping(roomId, period) List~Booking~
            +save(booking) void
        }
        class RoomRepository {
            <<interface>>
            +findById(roomId) Room
            +findSuitable(guestsCount) List~Room~
        }
    }

    namespace Adapters {
        class PostgresBookingRepository {
            -connectionFactory
            +findById(bookingId) Booking
            +findOverlapping(roomId, period) List~Booking~
            +save(booking) void
        }
        class PostgresRoomRepository {
            -connectionFactory
            +findById(roomId) Room
            +findSuitable(guestsCount) List~Room~
        }
    }

    BookingController --> BookingService : uses
    BookingService --> AvailabilityService : checks availability
    BookingService --> BookingRepository : uses port
    AvailabilityService --> BookingRepository : checks reservations
    AvailabilityService --> RoomRepository : searches rooms
    Booking "1" --> "1" Period : has
    Booking "1" --> "1" Money : cost
    Booking --> BookingStatus : status
    Room --> Period : checks availability
    PostgresBookingRepository ..|> BookingRepository : implements
    PostgresRoomRepository ..|> RoomRepository : implements
    PostgresBookingRepository ..> Booking : maps data
    PostgresRoomRepository ..> Room : maps data
```

## 13.4. Пояснение ответственности классов

- **BookingController** — входная точка сценария. Принимает запрос от рабочего приложения, передаёт данные в прикладной сервис и формирует ответ. Контроллер не должен самостоятельно выполнять SQL-запросы или реализовывать правила бронирования.
- **BookingService** — координирует создание, подтверждение и отмену брони. Он связывает проверку доступности с сохранением результата.
- **AvailabilityService** — проверяет, подходит ли номер по вместимости и свободен ли он на выбранный период.
- **Booking** — доменная сущность бронирования. Содержит статус и методы допустимых переходов, например `confirm()` и `cancel()`.
- **Room** — доменная сущность номера, содержащая вместимость и состояние номера.
- **Period** — отдельный тип для периода проживания. Метод `overlaps()` позволяет проверить пересечение периодов, а не дублировать эту логику в разных частях приложения.
- **Money** — отдельный тип денежной величины. Он хранит сумму и валюту, чтобы не работать с финансовыми значениями как с обычными числами с плавающей точкой.
- **BookingRepository** и **RoomRepository** — интерфейсы, определяющие, какие операции с данными нужны прикладной логике.
- **PostgresBookingRepository** и **PostgresRoomRepository** — конкретные реализации интерфейсов для PostgreSQL.

## 13.5. Принципы проектирования

1. **SRP — принцип единственной ответственности.** Контроллер отвечает за входящий запрос, сервис — за сценарий, доменная сущность — за свои правила, репозиторий — за хранение данных.
2. **DIP — принцип инверсии зависимостей.** `BookingService` зависит от интерфейса `BookingRepository`, а не от `PostgresBookingRepository`. Поэтому реализацию доступа к данным можно заменить, не переписывая бизнес-логику.
3. **Изоляция домена.** Классы `Booking`, `Room`, `Period` и `Money` не зависят от HTTP, Tkinter, PostgreSQL или конкретной библиотеки доступа к БД.
4. **Явное представление правил.** Пересечение периодов проверяется методом `Period.overlaps()`, а допустимые изменения состояния брони — методами класса `Booking`.
5. **Разделение моделей и инфраструктуры.** Репозитории отвечают за преобразование данных между хранилищем и доменными объектами; SQL не размещается в контроллерах и доменных сущностях.

## 13.6. Связь с другими заданиями

- Сущности `Booking` и `Room` взяты из доменной модели задания 6.
- Статусы `BookingStatus` согласованы с диаграммой состояний бронирования из задания 7.
- Проверка пересечения периодов основана на BR-02 и KNFR-02.
- Проверка вместимости основана на BR-03.
- Интерфейсы репозиториев и реализация для PostgreSQL соответствуют ADR-002.
- Разделение на входной компонент, бизнес-логику и доступ к данным раскрывает внутреннюю структуру сервера, ранее показанного на C2 и C3.

Диаграмма показывает, как функциональные компоненты сервера могут быть реализованы через взаимодействующие классы и интерфейсы, сохраняя изоляцию бизнес-логики от инфраструктурных деталей.
