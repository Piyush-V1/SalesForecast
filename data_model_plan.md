Project: Sales and Inventory Forecasting System
Project Goal

To build an AI-powered sales and inventory forecasting platform for small and medium businesses, helping them manage purchases, sales, stock levels, and future demand efficiently.

Core Modules (aligned with SDLC and forecasting features)
Module	Description
1. Product Management	Product catalog with category, supplier, cost, and pricing details.
2. Inventory Management	Tracks stock in/out, warehouse locations, reorder levels, and movement.
3. Sales Management	Sales orders, customers, invoices, and payments.
4. Purchase Management	Vendor purchase orders, receipts, and supplier invoices.
5. Forecasting and AI	Historical data and ML predictions (sales demand, reorder suggestions).
6. User and Role Management	Users, roles (Admin, Seller, Manager), permissions.
7. Reports and Alerts	KPIs, low stock alerts, and forecast accuracy tracking.
Entity List
1. Product Entities

Product

product_id (PK)

name

sku

category_id (FK → Category)

supplier_id (FK → Supplier)

unit_price

cost_price

reorder_level

created_at

updated_at

Category

category_id (PK)

name

description

2. Inventory Entities

Inventory

inventory_id (PK)

product_id (FK → Product)

warehouse_id (FK → Warehouse)

current_stock

last_updated

Warehouse

warehouse_id (PK)

name

location

contact_info

StockMovement

movement_id (PK)

product_id (FK → Product)

type (IN / OUT)

quantity

date

reference_id (order_id or purchase_id)

remarks

3. Sales Entities

Customer

customer_id (PK)

name

contact_number

email

address

SalesOrder

order_id (PK)

customer_id (FK → Customer)

order_date

total_amount

payment_status

delivery_status

SalesOrderItem

order_item_id (PK)

order_id (FK → SalesOrder)

product_id (FK → Product)

quantity

unit_price

discount

subtotal

4. Purchase Entities

Supplier

supplier_id (PK)

name

contact_number

email

address

PurchaseOrder

purchase_id (PK)

supplier_id (FK → Supplier)

order_date

total_amount

payment_status

PurchaseItem

purchase_item_id (PK)

purchase_id (FK → PurchaseOrder)

product_id (FK → Product)

quantity

unit_cost

subtotal

5. Forecasting Entities

ForecastRecord

forecast_id (PK)

product_id (FK → Product)

forecast_date

forecasted_sales

model_version

created_at

HistoricalSales

record_id (PK)

product_id (FK → Product)

date

actual_sales

created_at

6. User Entities

User

user_id (PK)

name

email

password_hash

role_id (FK → Role)

created_at

Role

role_id (PK)

role_name

permissions

7. Notification and Alert Entities

Alert

alert_id (PK)

type (low_stock / high_demand / delayed_order)

product_id (FK → Product)

message

created_at

resolved (boolean)

Relationships Summary

One Product → Many Inventory records (multi-warehouse).

One Product → Many SalesOrderItems and PurchaseItems.

One Product → Many ForecastRecords.

One Customer → Many SalesOrders.

One Supplier → Many PurchaseOrders.

AI Layer (Future Integration)

For the AI forecasting module:

Data Sources: HistoricalSales, Inventory, Seasonality, and External factors (CSV/API)

Output: Updates ForecastRecord table

ML Models: ARIMA, Prophet, or LSTM (depending on data type)