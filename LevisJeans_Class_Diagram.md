# ЛР7 — Диаграмма классов онлайн-магазина джинсов Levi’s

Диаграмма в `LevisJeans.qea`, пакет **«Лабораторная работа №7 — Диаграмма классов»**. Названия сверены с Use Case: **Пользователь** выполняет регистрацию и авторизацию; после входа он представлен как **Авторизованный пользователь**. Роли «Гость» в проекте нет. Отдельный класс `AuthorizedUser` описывает контекст активной сессии; постоянные роли аккаунта перечислены отдельно.

Параметры карточки и фильтра совпадают с Use Case: размер, посадка, крой, состав ткани, цвет и цена. Сортировка задана по цене или продаваемости. В связанном компонентном задании также исправлены остатки терминов про гостя, шины и рыболовные товары.

[PNG-предпросмотр](LevisJeans_Class_Diagram.png) · [SVG](LevisJeans_Class_Diagram.svg) · [настройка генерации](CODE_GENERATION.md).

**В диаграмме:** 106 классов и перечислений, 72 связей. Генерация настроена на PHP; типы атрибутов приведены к PostgreSQL 16.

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
    class SortDirection {
      +ASC
      +DESC
    }
    class SortField {
      +PRICE
      +POPULARITY
    }
    class users {
      +id: INTEGER
      +phone: CHAR(13)
      +password_hash: BYTEA
      +user_role_id: SMALLINT
      +user_status_id: INTEGER
      +created_at: TIMESTAMP
    }
    class user_roles {
      +id: SMALLINT
      +role_name: char(50)
    }
    class user_statuses {
      +id: INTEGER
      +status_name: char(50)
    }
    class sessions {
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
    class apartments {
      +id: INTEGER
      +street_id: INTEGER
      +house_number: char(20)
      +apartment_number: INTEGER
    }
    class streets {
      +id: INTEGER
      +city_id: INTEGER
      +street_type_id: INTEGER
      +street_name: char(100)
    }
    class street_types {
      +id: INTEGER
      +type_name: char(50)
    }
    class cities {
      +id: INTEGER
      +region_id: INTEGER
      +city_name: char(50)
    }
    class regions {
      +id: INTEGER
      +region_name: char(50)
    }
    class jeans {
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
    class product_categories {
      +id: SMALLINT
      +category_name: char(100)
    }
    class brands {
      +id: SMALLINT
      +brand_name: char(100)
    }
    class product_models {
      +id: SMALLINT
      +model_name: char(100)
    }
    class materials {
      +id: SMALLINT
      +material_name: char(100)
    }
    class compositions {
      +id: INTEGER
      +composition_name: char(100)
    }
    class fits {
      +id: INTEGER
      +fit_name: char(100)
    }
    class cuts {
      +id: INTEGER
      +cut_name: char(100)
    }
    class sizes {
      +id: INTEGER
      +size_value: INTEGER
    }
    class colors {
      +id: SMALLINT
      +color_name: char(50)
    }
    class product_pictures {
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
      +color: TEXT
      +minPrice: NUMERIC
      +composition: TEXT
      +maxPrice: NUMERIC
    }
    class JeansSort {
      +field: SortField
      +direction: TEXT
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
    class carts {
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
    class sales {
      +id: INTEGER
      +store_id: INTEGER
      +user_id: INTEGER
      + 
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
    class order_statuses {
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
    class transactions {
      +id: INTEGER
      +sale_id: INTEGER
      +user_id: INTEGER
      +provider_reference: char(100)
      +payment_method: char(30)
      +amount: INTEGER
      +paid_at: TIMESTAMP
      +successful: BOOLEAN
    }
    class store {
      +id: INTEGER
      +product_id: INTEGER
      +supplier_id: INTEGER
      +quantity: INTEGER
      +purchase_price: INTEGER
      +arrival_date: TIMESTAMP
    }
    class suppliers {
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
    class catalog {
      +id: INTEGER
      +product_id: INTEGER
      +retail_price: INTEGER
      +is_active: BOOLEAN
      +added_at: TIMESTAMP
    }
    class director {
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
    jeans --> product_categories
    jeans --> brands
    jeans --> product_models
    jeans --> materials
    jeans --> fits
    jeans --> colors
    jeans --> product_pictures
    jeans --> sizes
    jeans --> compositions
    jeans --> cuts
    catalog --> jeans
    store --> jeans
    store --> suppliers
    carts --> sessions
    carts --> jeans
    sales --> store
    sales --> users
    sales --> order_statuses
    sales --> apartments
    sessions --> users
    users --> user_roles
    users --> user_statuses
    transactions --> users
    apartments --> streets
    director --> users
    streets --> cities
    streets --> street_types
    cities --> regions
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
    JeansRepository ..> jeans
    OrderRepository ..> sales
    CartRepository ..> carts
    StockRepository ..> store
    UserRepository ..> users
    ReportRepository ..> director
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
    AuthorizedUser ..> users
    AuthorizedUser ..> sessions
```

`AuthorizedUser` — тот же пользователь с активной сессией, а не отдельная постоянная роль. В `UserRole` перечислены роли аккаунтов: USER, MANAGER, COURIER и DIRECTOR.
