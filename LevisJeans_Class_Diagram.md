# ЛР7 — Полная диаграмма классов онлайн-магазина джинсов Levi’s

Диаграмма в `LevisJeans.qea`, пакет **«Лабораторная работа №7 — Диаграмма классов»**. Раскладка блоков приведена к образцу NVIDIA: строка перечислений сверху, пять вертикальных колонок внутри рамок Models и Controllers. Предметные классы и названия адаптированы под джинсы Levi’s. [Открыть PNG-предпросмотр диаграммы](LevisJeans_Class_Diagram.png) · [SVG в векторном качестве](LevisJeans_Class_Diagram.svg). GitHub не отображает diff бинарного `.qea`, поэтому ниже также приведена видимая Mermaid-версия схемы.

**Состав диаграммы:** 109 элементов, включая 107 классов и перечислений и две группирующие рамки; 71 связь.

```mermaid
classDiagram
    class product_categories {
      +id: TINYINT
      +category_name: CHAR(100)
    }
    class brands {
      +id: TINYINT
      +brand_name: CHAR(100)
    }
    class product_models {
      +id: TINYINT
      +model_name: CHAR(100)
    }
    class materials {
      +id: TINYINT
      +material_name: CHAR(100)
    }
    class fits {
      +id: INT
      +fit_name: CHAR(100)
    }
    class colors {
      +id: TINYINT
      +color_name: CHAR(50)
    }
    class product_pictures {
      +id: INT
      +picture_url: CHAR(255)
    }
    class sizes {
      +id: INT
      +size_value: INT
    }
    class compositions {
      +id: INT
      +composition_name: CHAR(100)
    }
    class cuts {
      +id: INT
      +cut_name: CHAR(100)
    }
    class washes {
      +id: INT
      +wash_name: CHAR(100)
    }
    class genders {
      +id: TINYINT
      +gender_name: CHAR(50)
    }
    class jeans {
      +id: INT
      +name: CHAR(255)
      +category_id: TINYINT
      +model_id: TINYINT
      +material_id: TINYINT
      +cut_id: INT
      +fit_id: INT
      +color_id: INT
      +size_id: INT
      +composition_id: INT
      +picture_id: INT
      +brand_id: TINYINT
      +wash_id: INT
      +gender_id: TINYINT
    }
    class catalog {
      +id: INT
      +product_id: INT
      +retail_price: INT
      +is_active: BOOLEAN
      +added_at: TIMESTAMP
    }
    class store {
      +id: INT
      +product_id: INT
      +supplier_id: INT
      +quantity: INT
      +purchase_price: INT
      +arrival_date: TIMESTAMP
    }
    class suppliers {
      +id: INT
      +company_name: CHAR(100)
      +address: CHAR(150)
    }
    class carts {
      +id: INT
      +session_id: INT
      +product_id: INT
      +quantity: INT
    }
    class sales {
      +id: INT
      +store_id: INT
      +user_id: INT
      + : Object
      +sale_price: INT
      +quantity: INT
      +sold_quantity: INT
      +order_date: TIMESTAMP
      +sale_date: TIMESTAMP
      +order_status_id: INT
      +is_payed: BOOLEAN
      +apartment_id: INT
      +confirmation_date: TIMESTAMP
      +delivery_status_id: INT
      +pay_time: TIMESTAMP
    }
    class order_statuses {
      +id: INT
      +status_name: CHAR(50)
    }
    class sessions {
      +id: INT
      +user_id: INT
      +session_start_time: TIMESTAMP
      +session_end_time: TIMESTAMP
      +is_valid: BOOLEAN
    }
    class users {
      +id: INT
      +phone: BYTE(13)
      +password_hash: BYNARY(32)
      +user_role_id: TINYINT
      +user_status_id: INT
      +created_at: TIMESTAMP
    }
    class transactions {
      +id: INT
      +sale_id: INT
      +user_id: INT
      +provider_reference: CHAR(100)
      +payment_method: CHAR(30)
      +amount: INT
      +paid_at: TIMESTAMP
      +successful: BOOLEAN
    }
    class apartments {
      +id: INT
      +street_id: INT
      +house_number: CHAR(20)
      +apartment_number: INT
    }
    class user_roles {
      +id: TINYINT
      +role_name: CHAR(50)
    }
    class user_statuses {
      +id: INT
      +status_name: CHAR(50)
    }
    class director {
      +id: INT
      +user_id: INT
      +type: CHAR(50)
      +time_start: TIMESTAMP
      +time_end: TIMESTAMP
    }
    class streets {
      +id: INT
      +city_id: INT
      +street_type_id: INT
      +street_name: CHAR(100)
    }
    class street_types {
      +id: INT
      +type_name: CHAR(50)
    }
    class cities {
      +id: INT
      +region_id: INT
      +city_name: CHAR(50)
    }
    class regions {
      +id: INT
      +region_name: CHAR(50)
    }
    class JeansView {
      +id: INT
      +name: STRING
      +size: STRING
      +fit: STRING
      +cut: STRING
      +composition: STRING
      +color: STRING
      +price: DECIMAL
    }
    class JeansFilter {
      +size: STRING
      +fit: STRING
      +cut: STRING
      +color: STRING
      +minPrice: DECIMAL
      +maxPrice: DECIMAL
    }
    class JeansSort {
      +field: STRING
      +direction: STRING
    }
    class CatalogPage {
      +items: JeansView[]
      +page: INT
      +pageSize: INT
      +totalPages: INT
    }
    class CatalogList {
      +items: JeansView[]
      +total: INT
    }
    class StockCheck {
      +productId: INT
      +sizeId: INT
      +availableQuantity: INT
    }
    class CartItem {
      +jeansId: INT
      +sizeId: INT
      +quantity: INT
      +unitPrice: DECIMAL
    }
    class CartRow {
      +name: STRING
      +size: STRING
      +quantity: INT
      +lineTotal: DECIMAL
    }
    class CartList {
      +items: CartRow[]
      +total: DECIMAL
    }
    class Order {
      +id: INT
      +userId: INT
      +status: OrderStatus
      +createdAt: DATETIME
      +total: DECIMAL
    }
    class OrderItem {
      +jeansId: INT
      +sizeId: INT
      +quantity: INT
      +price: DECIMAL
    }
    class OrderList {
      +items: Order[]
      +total: INT
    }
    class OrderHistoryRow {
      +orderId: INT
      +date: DATETIME
      +status: STRING
      +total: DECIMAL
    }
    class DeliveryData {
      +addressId: INT
      +recipientPhone: STRING
      +deliveryTime: DATETIME
      +deliveryCost: DECIMAL
    }
    class PaymentData {
      +orderId: INT
      +amount: DECIMAL
      +method: STRING
    }
    class RegistrationData {
      +phone: STRING
      +password: STRING
      +smsCode: STRING
    }
    class SmsCode {
      +phone: STRING
      +code: STRING
      +expiresAt: DATETIME
    }
    class ReportPeriod {
      +from: DATETIME
      +to: DATETIME
    }
    class ReportRow {
      +jeansName: STRING
      +quantity: INT
      +revenue: DECIMAL
    }
    class SalesReport {
      +period: ReportPeriod
      +rows: ReportRow[]
      +total: DECIMAL
    }
    class Invoice {
      +id: INT
      +supplierId: INT
      +arrivalDate: DATETIME
      +items: StoreItem[]
    }
    class StoreItem {
      +jeansId: INT
      +sizeId: INT
      +quantity: INT
      +purchasePrice: DECIMAL
    }
    class UserSession {
      +userId: INT
      +startedAt: DATETIME
      +expiresAt: DATETIME
    }
    class PageRequest {
      +page: INT
      +pageSize: INT
      +sort: JeansSort
    }
    class AuthenticationResult {
      +userId: INT
      +role: STRING
      +success: BOOLEAN
    }
    class UserRole {
    }
    class UserStatus {
    }
    class OrderStatus {
    }
    class DeliveryStatus {
    }
    class PaymentStatus {
    }
    class JeansSizeType {
    }
    class SortDirection {
    }
    class ServerController {
      +handleRequest()
      +dispatchByRole()
    }
    class GuestController {
      +showCatalog()
      +register()
      +login()
      +verifySms()
    }
    class UserController {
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
    class CartController {
      +addItem()
      +removeItem()
      +updateQuantity()
      +getCart()
    }
    class OrderController {
      +createOrder()
      +getOrderHistory()
      +getOrderDetails()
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
    class SupplierController {
      +importInvoice()
      +getSupplier()
    }
    class DeliveryController {
      +getPendingDeliveries()
      +setDeliveryData()
      +updateStatus()
    }
    class ReportController {
      +getProfitReport()
      +getTopSellingReport()
      +getProfitabilityReport()
    }
    class PrintReportController {
      +print()
    }
    class DataBaseController {
      +query()
      +execute()
    }
    class SmsController {
      +sendCode()
    }
    class PaymentSystemController {
      +charge()
      +getTransactionStatus()
    }
    class NetworkPrinterController {
      +printDocument()
    }
    class GuestPageController {
      +renderRegistration()
      +renderLogin()
    }
    class CatalogPageController {
      +renderCatalog()
      +renderJeansDetails()
    }
    class CartPageController {
      +renderCart()
    }
    class CheckoutPageController {
      +renderCheckout()
      +renderPayment()
    }
    class OrderHistoryController {
      +renderHistory()
    }
    class StockManagementController {
      +renderStock()
      +renderAddStockForm()
    }
    class CatalogManagementController {
      +renderEditForm()
      +saveCatalogItem()
    }
    class DeliveryPageController {
      +renderDeliveryForm()
    }
    class ReportPageController {
      +renderReport()
      +selectPeriod()
    }
    class SmsGatewayController {
      +sendSms()
    }
    class PaymentGatewayController {
      +submitPayment()
    }
    class SupplierIntegrationController {
      +fetchInvoice()
    }
    class UserRepository {
      +findByPhone()
      +saveUser()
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
    jeans --> washes
    jeans --> genders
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
    ServerController ..> GuestController
    ServerController ..> UserController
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
```

## Модели джинсов
Карточка товара и фильтры учитывают размер, посадку, крой, состав ткани, цвет и цену; классы справочников и сущность `jeans` связывают параметры с каталогом, складом и заказом.

Полная модель вместе с атрибутами, методами и геометрией диаграммы сохранена в `LevisJeans.qea`.
