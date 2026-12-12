# ЛР7 — Диаграмма классов онлайн-магазина джинсов Levi’s

Это читаемое представление диаграммы, добавленной в `LevisJeans.qea` (пакет **«Лабораторная работа №7 — Диаграмма классов»**). GitHub не показывает diff бинарных `.qea`, поэтому Mermaid-схема ниже позволяет увидеть состав классов прямо в репозитории.

```mermaid
classDiagram
    class jeans {
      +id: INT
      +name: CHAR(255)
      +category_id: TINYINT
      +brand_id: TINYINT
      +model_id: TINYINT
      +material_id: TINYINT
      +composition_id: INT
      +fit_id: INT
      +cut_id: INT
      +color_id: INT
      +size_id: INT
      +wash_id: INT
      +gender_id: TINYINT
      +picture_id: INT
    }
    class product_categories { +id; +category_name }
    class brands { +id; +brand_name }
    class product_models { +id; +model_name }
    class materials { +id; +material_name }
    class compositions { +id; +composition_name }
    class fits { +id; +fit_name }
    class cuts { +id; +cut_name }
    class sizes { +id; +size_value }
    class colors { +id; +color_name }
    class washes { +id; +wash_name }
    class genders { +id; +gender_name }
    class product_pictures { +id; +picture_url }
    class catalog { +id; +product_id; +retail_price; +is_active }
    class store { +id; +product_id; +supplier_id; +quantity; +purchase_price }
    class suppliers { +id; +company_name; +address }
    class carts { +id; +session_id; +product_id; +quantity }
    class sales { +id; +store_id; +user_id; +sale_price; +quantity; +order_status_id; +delivery_status_id }
    class order_statuses { +id; +status_name }
    class sessions { +id; +user_id; +session_start_time; +session_end_time }
    class users { +id; +phone; +password_hash; +user_role_id; +user_status_id }
    class user_roles { +id; +role_name }
    class user_statuses { +id; +status_name }
    class transactions { +id; +sale_id; +user_id; +amount; +paid_at; +successful }
    class apartments { +id; +street_id; +house_number; +apartment_number }
    class streets { +id; +city_id; +street_type_id; +street_name }
    class street_types { +id; +type_name }
    class cities { +id; +region_id; +city_name }
    class regions { +id; +region_name }
    class director { +id; +user_id; +type; +time_start; +time_end }

    jeans --> product_categories
    jeans --> brands
    jeans --> product_models
    jeans --> materials
    jeans --> compositions
    jeans --> fits
    jeans --> cuts
    jeans --> sizes
    jeans --> colors
    jeans --> washes
    jeans --> genders
    jeans --> product_pictures
    catalog --> jeans
    store --> jeans
    store --> suppliers
    carts --> jeans
    carts --> sessions
    sales --> store
    sales --> users
    sales --> order_statuses
    sales --> apartments
    sessions --> users
    users --> user_roles
    users --> user_statuses
    transactions --> users
    apartments --> streets
    streets --> cities
    streets --> street_types
    cities --> regions
    director --> users
```

**Предметные параметры джинсов:** категория, модель, материал и состав ткани, посадка, крой, размер, цвет, обработка денима, целевая категория и фотография. Схема сохраняет принятую в проекте нормализацию: параметры вынесены в отдельные справочники.
