# 6. Диаграмма классов предметной области

[← 5. User Stories](05-user-stories.md) · [README](../README.md) · [Далее: 7. Диаграммы состояний →](07-state-diagrams.md)

Диаграмма описывает **структуру домена** на бизнес-уровне: сущности, атрибуты, поведение и связи. Здесь **нет** технической детализации — таблиц, ключей, индексов, сервисов, DTO. Источники: [глоссарий и сущности](04-domain-analysis.md), [правила](04-domain-analysis.md#43-бизнес-правила), [требования](05-user-stories.md).

## 6.1. Правила построения (из лекции)

- Имя класса — существительное в единственном числе на английском (`Booking`, а не `Bookings`); русские термины — в [таблице соответствия](#63-соответствие-классов-глоссарию).
- Статус — **не строка**, а отдельный тип-перечисление (`BookingStatus`); значения совпадают с состояниями из [документа 7](07-state-diagrams.md).
- Значение со своей логикой — отдельный класс: `Money` вместо `Double`, `Period` вместо двух дат.
- Переходы из диаграмм состояний — **методы** классов (`confirm()`, `cancel()`, `checkIn()`); бизнес-правила видны в именах методов и примечаниях.
- Композиция (`*--`) — часть не живёт без целого (`Invoice` — `InvoiceLine`); ассоциация — связь независимых объектов; наследование не используется, потому что реальной иерархии понятий в домене нет.

## 6.2. Основная диаграмма

```mermaid
classDiagram
    direction TB

    class Building {
        +name: String
        +address: String
    }
    class RoomCategory {
        +name: String
        +capacity: Integer
        +description: String
    }
    class Tariff {
        +season: Period
        +pricePerNight: Money
    }
    class Room {
        +number: String
        +floor: Integer
        -status: RoomStatus
        +isAvailable(period) Boolean
        +occupy()
        +release()
        +finishCleaning()
        +sendToRepair(period)
        +returnFromRepair()
    }
    class Guest {
        +fullName: String
        +document: String
        +phone: String
        +email: String
    }
    class Company {
        +name: String
        +taxId: String
        +contactPerson: String
    }
    class Contract {
        +number: String
        +validity: Period
        +discountPercent: Integer
        -status: ContractStatus
        +activate()
        +terminate()
        +expire()
        +isValidOn(date) Boolean
    }
    class Booking {
        +number: String
        +period: Period
        +guestsCount: Integer
        +cost: Money
        +prepayment: Money
        -status: BookingStatus
        +calcCost() Money
        +confirm()
        +cancel()
        +markNoShow()
        +checkIn()
        +complete()
    }
    class Stay {
        +checkInAt: DateTime
        +checkOutAt: DateTime
        -status: StayStatus
        +addServiceOrder(order)
        +checkOut()
    }
    class ServiceType {
        +name: String
        +price: Money
    }
    class ServiceOrder {
        +quantity: Integer
        +priceOnDate: Money
        -status: ServiceOrderStatus
        +execute()
        +cancel()
    }
    class Invoice {
        +number: String
        +total: Money
        +dueDate: Date
        -status: InvoiceStatus
        +addLine(line)
        +registerPayment(payment)
        +cancel()
        +balance() Money
    }
    class InvoiceLine {
        +description: String
        +amount: Money
    }
    class Payment {
        +amount: Money
        +method: PaymentMethod
        +paidAt: DateTime
    }
    class Complaint {
        +text: String
        +submittedAt: Date
        +answer: String
        -status: ComplaintStatus
        +takeToWork(employee)
        +resolve(answer)
        +reject(reason)
        +isOverdue() Boolean
    }
    class Employee {
        +fullName: String
        +role: EmployeeRole
    }
    class Money {
        <<value object>>
        +amount: Decimal
        +currency: String
    }
    class Period {
        <<value object>>
        +startDate: Date
        +endDate: Date
    }

    Building "1" *-- "1..*" Room : содержит
    RoomCategory "1" --> "0..*" Room : классифицирует
    RoomCategory "1" --> "1..*" Tariff : имеет цены
    Room "1" <-- "0..*" Booking : закреплён за
    Guest "1" <-- "0..*" Booking : бронирует
    Company "0..1" <-- "0..*" Booking : оплачивает по договору
    Company "1" --> "0..*" Contract : заключает
    Contract "0..1" <-- "0..*" Booking : по договору
    Booking "1" --> "0..1" Stay : порождает
    Stay "*" --> "1..*" Guest : проживают
    Stay "*" --> "1" Room : в номере
    Stay "1" *-- "0..*" ServiceOrder : содержит
    ServiceType "1" <-- "0..*" ServiceOrder : вид услуги
    Employee "0..1" <-- "0..*" ServiceOrder : выполняет
    Invoice "*" --> "1" Stay : за проживание
    Company "0..1" <-- "0..*" Invoice : выставлен на
    Invoice "1" *-- "1..*" InvoiceLine : состоит из
    Invoice "1" --> "0..*" Payment : оплачивается
    Guest "1" <-- "0..*" Complaint : подаёт
    Stay "0..1" <-- "0..*" Complaint : относится к
    Employee "0..1" <-- "0..*" Complaint : обрабатывает

    note for Booking "BR-02: периоды броней одного номера не пересекаются; BR-03: guestsCount не больше capacity категории; BR-18: цена фиксируется при confirm()"
    note for Room "BR-08: заселять можно только при статусе Свободен; BR-14: после выезда статус Требует уборки"
    note for Contract "BR-10: скидка действует только при статусе Действует; BR-20: бронь по договору только после activate()"
    note for Invoice "BR-17: счёт Оплачен не изменяется"
    note for Complaint "BR-15: ответ не позднее 3 рабочих дней"
```

### Перечисления (статусы и типы)

Значения статусов — это состояния из [диаграмм состояний](07-state-diagrams.md); если в одном месте значение меняется, второй документ нужно проверить.

```mermaid
classDiagram
    class BookingStatus {
        <<enumeration>>
        New
        Confirmed
        CheckedIn
        Completed
        Cancelled
        NoShow
    }
    class RoomStatus {
        <<enumeration>>
        Free
        Occupied
        NeedsCleaning
        OutOfOrder
    }
    class ContractStatus {
        <<enumeration>>
        Draft
        Active
        Expired
        Terminated
    }
    class InvoiceStatus {
        <<enumeration>>
        Issued
        PartiallyPaid
        Paid
        Overdue
        Cancelled
    }
    class ComplaintStatus {
        <<enumeration>>
        New
        InProgress
        Resolved
        Rejected
    }
    class StayStatus {
        <<enumeration>>
        Staying
        Finished
    }
    class ServiceOrderStatus {
        <<enumeration>>
        Ordered
        Done
        Cancelled
    }
    class PaymentMethod {
        <<enumeration>>
        Card
        Cash
        BankTransfer
    }
    class EmployeeRole {
        <<enumeration>>
        Administrator
        BookingManager
        Housekeeping
        Accountant
        Director
    }
```

**Русские названия значений**

| Перечисление | Значение | Название |
|---|---|---|
| `BookingStatus` | `New` | Новая |
| `BookingStatus` | `Confirmed` | Подтверждена |
| `BookingStatus` | `CheckedIn` | Заселена |
| `BookingStatus` | `Completed` | Завершена |
| `BookingStatus` | `Cancelled` | Отменена |
| `BookingStatus` | `NoShow` | Незаезд |
| `RoomStatus` | `Free` | Свободен |
| `RoomStatus` | `Occupied` | Занят |
| `RoomStatus` | `NeedsCleaning` | Требует уборки |
| `RoomStatus` | `OutOfOrder` | На ремонте |
| `ContractStatus` | `Draft` | Черновик |
| `ContractStatus` | `Active` | Действует |
| `ContractStatus` | `Expired` | Истёк |
| `ContractStatus` | `Terminated` | Расторгнут |
| `InvoiceStatus` | `Issued` | Выставлен |
| `InvoiceStatus` | `PartiallyPaid` | Частично оплачен |
| `InvoiceStatus` | `Paid` | Оплачен |
| `InvoiceStatus` | `Overdue` | Просрочен |
| `InvoiceStatus` | `Cancelled` | Аннулирован |
| `ComplaintStatus` | `New` | Новая |
| `ComplaintStatus` | `InProgress` | В работе |
| `ComplaintStatus` | `Resolved` | Решена |
| `ComplaintStatus` | `Rejected` | Отклонена |
| `StayStatus` | `Staying` | Проживает |
| `StayStatus` | `Finished` | Завершено |
| `ServiceOrderStatus` | `Ordered` | Заказан |
| `ServiceOrderStatus` | `Done` | Выполнен |
| `ServiceOrderStatus` | `Cancelled` | Отменён |
| `PaymentMethod` | `Card` | Карта |
| `PaymentMethod` | `Cash` | Наличные |
| `PaymentMethod` | `BankTransfer` | Безналичный перевод |
| `EmployeeRole` | `Administrator` | Администратор |
| `EmployeeRole` | `BookingManager` | Менеджер по бронированию |
| `EmployeeRole` | `Housekeeping` | Служба обслуживания |
| `EmployeeRole` | `Accountant` | Бухгалтер |
| `EmployeeRole` | `Director` | Руководитель |

## 6.3. Соответствие классов глоссарию

| Класс | Термин | Бизнес-правила |
|---|---|---|
| `Building` | Корпус | — |
| `Room` | Номер | BR-02, 08, 14, 16 |
| `RoomCategory` | Категория номера | BR-03 |
| `Tariff` | Тариф | BR-11, 18 |
| `Guest` | Гость | BR-07, 09 |
| `Company` | Фирма | — |
| `Contract` | Договор | BR-10, 20, 21 |
| `Booking` | Бронь | BR-01–06, 18, 19, 21 |
| `Stay` | Проживание | BR-01, 07, 12, 13 |
| `ServiceType` / `ServiceOrder` | Услуга / Заказ услуги | BR-12 |
| `Invoice` / `InvoiceLine` | Счёт / Строка счёта | BR-13, 17 |
| `Payment` | Платёж | BR-04, 17 |
| `Complaint` | Жалоба | BR-15 |
| `Employee` | Сотрудник | — |
| `Money`, `Period` | Деньги, Период | — |

## 6.4. Как диаграмма связана с остальными артефактами

| Что на диаграмме | Откуда |
|---|---|
| Классы и атрибуты | Сущности из [документа 4](04-domain-analysis.md#44-сущности-предметной-области) |
| Типы статусов | Состояния из [документа 7](07-state-diagrams.md) |
| Методы `confirm()`, `cancel()`, `checkIn()`… | Переходы диаграмм состояний |
| Кто и когда вызывает методы | Шаги [Activity-диаграмм](03-activity-diagrams.md) |
| Примечания с `BR-xx` | Ромбы процессов и [бизнес-правила](04-domain-analysis.md#43-бизнес-правила) |
| Связь `Booking` — `Stay` — `Invoice` | Цепочка UC-02 → UC-07 → UC-09 |

## 6.5. Проверка

- Нет технических деталей (таблиц, внешних ключей, сервисов). ✔
- Все классы из глоссария присутствуют; дублирующих классов нет. ✔
- Групповая бронь не вынесена в отдельный класс — это набор `Booking` по одному `Contract` (BR-21). ✔
- «Забронирован» не является статусом `Room` — занятость на даты определяется пересечением периодов `Booking` (BR-02). ✔
- Атрибут `status` во всех классах с жизненным циклом имеет тип-перечисление, а не `String`. ✔
