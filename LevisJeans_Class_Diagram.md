# ЛР7 — Диаграмма классов онлайн-магазина джинсов Levi’s

Диаграмма в `LevisJeans.qea`, пакет **«Лабораторная работа №7 — Диаграмма классов»**. Структура повторяет NVIDIA: пакет `levis` содержит вложенные `Models` и `Controllers`, классы предметной области и модели таблиц PostgreSQL, контроллеры сценариев и перечисления.

Названия и поля сверены с предыдущими Use Case. **Пользователь** проходит регистрацию и авторизацию; после входа он представлен как **Авторизованный пользователь**. «Гостя» в проекте нет. Поля карточки и фильтра — только прежние критерии: размер, посадка, крой, состав ткани, цвет и цена; сортировка — по цене или продаваемости.

[PNG-предпросмотр](LevisJeans_Class_Diagram.png) · [SVG](LevisJeans_Class_Diagram.svg) · [настройка генерации](CODE_GENERATION.md).

**В диаграмме:** 105 классов/перечислений, 72 связи. Для всех элементов настроена генерация PHP; типы полей согласованы с PostgreSQL 16.

```mermaid
classDiagram
    class UserRole {
      +USER
      +MANAGER
      +COURIER
      +DIRECTOR
    }
    class UserStatus {
      +PENDING_SMS
      +ACTIVE
      +BLOCKED
    }
    class OrderStatus {
      +CREATED
      +PAID
      +CONFIRMED
      +IN_DELIVERY
      +DELIVERED
      +CANCELLED
    }
    class DeliveryStatus {
      +PENDING
      +ASSIGNED
      +IN_TRANSIT
      +DELIVERED
      +CANCELLED
    }
    class PaymentStatus {
      +PENDING
      +PAID
      +FAILED
      +REFUNDED
    }
    class SortField {
      +PRICE
      +POPULARITY
    }
    class User {
      +id: INTEGER
      +phone: CHAR(13)
      +password_hash: BYTEA
      +user_role_id: SMALLINT
      +user_status_id: INTEGER
      +created_at: TIMESTAMP
    }
    class Role {
      +id: SMALLINT
      +role_name: char(50)
    }
    class AccountStatusRecord {
      +id: INTEGER
      +status_name: char(50)
    }
    class Session {
      +id: INTEGER
      +user_id: INTEGER
      +session_start_time: TIMESTAMP
      +session_end_time: TIMESTAMP
      +is_valid: BOOLEAN
    }
    class UserSession {
      +userId: INTEGER
      +startedAt: TIMESTAMP
      +expiresAt: TIMESTAMP
    }
    class RegistrationData {
      +phone: TEXT
      +password: TEXT
      +smsCode: TEXT
    }
    class SmsCode {
      +phone: TEXT
      +code: TEXT
      +expiresAt: TIMESTAMP
    }
    class AuthorizedUser {
      +userId: BIGINT
      +sessionId: BIGINT
      +role: UserRole
      +authenticatedAt: TIMESTAMP
    }
    class AuthenticationResult {
      +userId: INTEGER
      +role: TEXT
      +success: BOOLEAN
    }
    class Address {
      +id: INTEGER
      +street_id: INTEGER
      +house_number: char(20)
      +apartment_number: INTEGER
    }
    class Street {
      +id: INTEGER
      +city_id: INTEGER
      +street_type_id: INTEGER
      +street_name: char(100)
    }
    class StreetType {
      +id: INTEGER
      +type_name: char(50)
    }
    class City {
      +id: INTEGER
      +region_id: INTEGER
      +city_name: char(50)
    }
    class Region {
      +id: INTEGER
      +region_name: char(50)
    }
    class Jeans {
      +id: INTEGER
      +name: char(255)
      +category_id: SMALLINT
      +model_id: SMALLINT
      +material_id: SMALLINT
      +cut_id: INTEGER
      +fit_id: INTEGER
      +color_id: INTEGER
      +size_id: INTEGER
      +composition_id: INTEGER
      +picture_id: INTEGER
      +brand_id: SMALLINT
    }
    class JeansCategory {
      +id: SMALLINT
      +category_name: char(100)
    }
    class Brand {
      +id: SMALLINT
      +brand_name: char(100)
    }
    class JeansModel {
      +id: SMALLINT
      +model_name: char(100)
    }
    class DenimMaterial {
      +id: SMALLINT
      +material_name: char(100)
    }
    class FabricComposition {
      +id: INTEGER
      +composition_name: char(100)
    }
    class Fit {
      +id: INTEGER
      +fit_name: char(100)
    }
    class JeansCut {
      +id: INTEGER
      +cut_name: char(100)
    }
    class JeansSize {
      +id: INTEGER
      +size_value: INTEGER
    }
    class Color {
      +id: SMALLINT
      +color_name: char(50)
    }
    class JeansPicture {
      +id: INTEGER
      +picture_url: char(255)
    }
    class JeansView {
      +id: INTEGER
      +name: TEXT
      +size: TEXT
      +fit: TEXT
      +cut: TEXT
      +composition: TEXT
      +color: TEXT
      +price: NUMERIC
    }
    class JeansFilter {
      +size: TEXT
      +fit: TEXT
      +cut: TEXT
      +composition: TEXT
      +color: TEXT
      +price: NUMERIC
    }
    class JeansSort {
      +field: SortField
    }
    class CatalogList {
      +items: array
      +total: INTEGER
    }
    class CatalogPage {
      +items: array
      +page: INTEGER
      +pageSize: INTEGER
      +totalPages: INTEGER
    }
    class PageRequest {
      +page: INTEGER
      +pageSize: INTEGER
      +sort: JeansSort
    }
    class StockCheck {
      +productId: INTEGER
      +sizeId: INTEGER
      +availableQuantity: INTEGER
    }
    class Cart {
      +id: INTEGER
      +session_id: INTEGER
      +product_id: INTEGER
      +quantity: INTEGER
    }
    class CartItem {
      +jeansId: INTEGER
      +sizeId: INTEGER
      +quantity: INTEGER
      +unitPrice: NUMERIC
    }
    class CartRow {
      +name: TEXT
      +size: TEXT
      +quantity: INTEGER
      +lineTotal: NUMERIC
    }
    class CartList {
      +items: array
      +total: NUMERIC
    }
    class Sale {
      +id: INTEGER
      +store_id: INTEGER
      +user_id: INTEGER
      +sale_price: INTEGER
      +quantity: INTEGER
      +sold_quantity: INTEGER
      +order_date: TIMESTAMP
      +sale_date: TIMESTAMP
      +order_status_id: INTEGER
      +is_payed: BOOLEAN
      +apartment_id: INTEGER
      +confirmation_date: TIMESTAMP
      +delivery_status_id: INTEGER
      +pay_time: TIMESTAMP
    }
    class OrderStatusRecord {
      +id: INTEGER
      +status_name: char(50)
    }
    class Order {
      +id: INTEGER
      +userId: INTEGER
      +status: OrderStatus
      +createdAt: TIMESTAMP
      +total: NUMERIC
    }
    class OrderItem {
      +jeansId: INTEGER
      +sizeId: INTEGER
      +quantity: INTEGER
      +price: NUMERIC
    }
    class OrderList {
      +items: array
      +total: INTEGER
    }
    class OrderHistoryRow {
      +orderId: INTEGER
      +date: TIMESTAMP
      +status: TEXT
      +total: NUMERIC
    }
    class PaymentData {
      +orderId: INTEGER
      +amount: NUMERIC
      +method: TEXT
    }
    class Transaction {
      +id: INTEGER
      +sale_id: INTEGER
      +user_id: INTEGER
      +provider_reference: char(100)
      +payment_method: char(30)
      +amount: INTEGER
      +paid_at: TIMESTAMP
      +successful: BOOLEAN
    }
    class StockBatch {
      +id: INTEGER
      +product_id: INTEGER
      +supplier_id: INTEGER
      +quantity: INTEGER
      +purchase_price: INTEGER
      +arrival_date: TIMESTAMP
    }
    class Supplier {
      +id: INTEGER
      +company_name: char(100)
      +address: char(150)
    }
    class Invoice {
      +id: INTEGER
      +supplierId: INTEGER
      +arrivalDate: TIMESTAMP
      +items: array
    }
    class StoreItem {
      +jeansId: INTEGER
      +sizeId: INTEGER
      +quantity: INTEGER
      +purchasePrice: NUMERIC
    }
    class DeliveryData {
      +addressId: INTEGER
      +recipientPhone: TEXT
      +deliveryTime: TIMESTAMP
      +deliveryCost: NUMERIC
    }
    class CatalogItem {
      +id: INTEGER
      +product_id: INTEGER
      +retail_price: INTEGER
      +is_active: BOOLEAN
      +added_at: TIMESTAMP
    }
    class DirectorReportSettings {
      +id: INTEGER
      +user_id: INTEGER
      +type: char(50)
      +time_start: TIMESTAMP
      +time_end: TIMESTAMP
    }
    class ReportPeriod {
      +from: TIMESTAMP
      +to: TIMESTAMP
    }
    class ReportRow {
      +jeansName: TEXT
      +quantity: INTEGER
      +revenue: NUMERIC
    }
    class SalesReport {
      +period: ReportPeriod
      +rows: array
      +total: NUMERIC
    }
    class ServerController {
      +handleRequest()
      +dispatchByRole()
    }
    class UserController {
      +showPublicCatalog()
      +register()
      +login()
      +verifySms()
    }
    class AuthorizedUserController {
      +showCatalog()
      +showCart()
      +placeOrder()
      +showOrderHistory()
      +logout()
    }
    class ManagerController {
      +listPendingOrders()
      +confirmOrder()
      +manageCatalog()
      +manageStock()
    }
    class CourierController {
      +listDeliveries()
      +updateDeliveryStatus()
    }
    class DirectorController {
      +showReports()
      +printReport()
    }
    class AuthenticationController {
      +authenticate()
      +logout()
    }
    class RegistrationController {
      +register()
      +sendSmsCode()
    }
    class SmsVerificationController {
      +verifyCode()
      +resendCode()
    }
    class SessionController {
      +createSession()
      +invalidateSession()
    }
    class CatalogController {
      +listJeans()
      +getJeansDetails()
      +getTopSellingJeans()
    }
    class NavigationController {
      +getPage()
    }
    class FilterSortingController {
      +filterJeans()
      +sortJeans()
    }
    class CatalogPageController {
      +renderCatalog()
      +renderJeansDetails()
    }
    class UserPageController {
      +renderRegistration()
      +renderLogin()
    }
    class CartController {
      +addItem()
      +removeItem()
      +updateQuantity()
      +getCart()
    }
    class CartPageController {
      +renderCart()
    }
    class CheckoutPageController {
      +renderCheckout()
      +renderPayment()
    }
    class OrderController {
      +createOrder()
      +getOrderHistory()
      +getOrderDetails()
    }
    class OrderHistoryController {
      +renderHistory()
    }
    class JeansRepository {
      +findById()
      +search()
      +save()
    }
    class OrderRepository {
      +findByUser()
      +saveOrder()
    }
    class CartRepository {
      +loadCart()
      +saveCart()
    }
    class UserRepository {
      +findByPhone()
      +saveUser()
    }
    class StockRepository {
      +getAvailability()
      +receiveStock()
    }
    class ReportRepository {
      +aggregateSales()
    }
    class AddressRepository {
      +findAddress()
      +saveAddress()
    }
    class SessionRepository {
      +findActive()
      +closeSession()
    }
    class DataBaseController {
      +query()
      +execute()
    }
    class PaymentController {
      +createPayment()
      +confirmPayment()
    }
    class StoreController {
      +listStock()
      +addStock()
      +updateStock()
    }
    class StockManagementController {
      +renderStock()
      +renderAddStockForm()
    }
    class CatalogManagementController {
      +renderEditForm()
      +saveCatalogItem()
    }
    class SupplierController {
      +importInvoice()
      +getSupplier()
    }
    class SupplierIntegrationController {
      +fetchInvoice()
    }
    class DeliveryController {
      +getPendingDeliveries()
      +setDeliveryData()
      +updateStatus()
    }
    class DeliveryPageController {
      +renderDeliveryForm()
    }
    class SmsGatewayController {
      +sendSms()
    }
    class SmsController {
      +sendCode()
    }
    class ReportController {
      +getProfitReport()
      +getTopSellingReport()
      +getProfitabilityReport()
    }
    class ReportPageController {
      +renderReport()
      +selectPeriod()
    }
    class PrintReportController {
      +print()
    }
    class PaymentSystemController {
      +charge()
      +getTransactionStatus()
    }
    class PaymentGatewayController {
      +submitPayment()
    }
    class NetworkPrinterController {
      +printDocument()
    }
    Jeans --> JeansCategory
    Jeans --> Brand
    Jeans --> JeansModel
    Jeans --> DenimMaterial
    Jeans --> Fit
    Jeans --> Color
    Jeans --> JeansPicture
    Jeans --> JeansSize
    Jeans --> FabricComposition
    Jeans --> JeansCut
    CatalogItem --> Jeans
    StockBatch --> Jeans
    StockBatch --> Supplier
    Cart --> Session
    Cart --> Jeans
    Sale --> StockBatch
    Sale --> User
    Sale --> OrderStatusRecord
    Sale --> Address
    Session --> User
    User --> Role
    User --> AccountStatusRecord
    Transaction --> User
    Address --> Street
    DirectorReportSettings --> User
    Street --> City
    Street --> StreetType
    City --> Region
    CatalogController ..> JeansRepository
    CatalogController ..> FilterSortingController
    FilterSortingController ..> JeansFilter
    FilterSortingController ..> JeansSort
    CatalogController ..> CatalogPage
    CatalogPage ..> JeansView
    CartController ..> CartRepository
    CartController ..> CartList
    CartList ..> CartRow
    OrderController ..> OrderRepository
    OrderController ..> OrderHistoryRow
    OrderController ..> DeliveryData
    PaymentController ..> PaymentData
    AuthenticationController ..> UserRepository
    RegistrationController ..> SmsVerificationController
    SmsVerificationController ..> SmsGatewayController
    StoreController ..> StockRepository
    SupplierController ..> SupplierIntegrationController
    ReportController ..> ReportRepository
    ReportController ..> SalesReport
    ServerController ..> UserController
    ServerController ..> AuthorizedUserController
    ServerController ..> ManagerController
    ServerController ..> CourierController
    ServerController ..> DirectorController
    JeansRepository ..> Jeans
    OrderRepository ..> Sale
    CartRepository ..> Cart
    StockRepository ..> StockBatch
    UserRepository ..> User
    ReportRepository ..> DirectorReportSettings
    CatalogController ..> JeansView
    CartController ..> CartItem
    OrderController ..> Order
    Order ..> OrderItem
    Order ..> OrderStatus
    DeliveryController ..> DeliveryData
    PaymentSystemController ..> PaymentData
    SessionController ..> UserSession
    DataBaseController ..> JeansRepository
    DataBaseController ..> OrderRepository
    JeansSort ..> SortField
    AuthorizedUser ..> User
    AuthorizedUser ..> Session
```

`UserRole` хранит постоянные роли аккаунта; `AuthorizedUser` представляет того же пользователя с активной сессией. Дополнительные параметры джинсов в диаграмму не добавлялись.
