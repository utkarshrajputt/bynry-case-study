Name : Utkarsh Rajput

Email : utkarshrajput1583@gmail.com

Phone : +91-8866994084

# StockFlow Case Study Solution

Hey, here’s my solution for the StockFlow case study. I worked through the three parts as best I could in the time given. I tried to keep things clear and practical, focusing on what makes sense for a small business inventory system. I used some tools to check my code, but I made sure to think through the requirements and make decisions based on what the platform needs.

## Part 1: Fixing the Product Creation Code

The original code for adding products had some problems that could mess things up in production. Here’s what I found and how I fixed it.

### Problems

- **No Input Checks**: The code grabs data like `name`, `sku`, etc., without checking if they’re there or valid. This could crash if something’s missing.
- **SKU Not Unique**: It doesn’t check if the SKU already exists, which is bad since SKUs must be unique.
- **Two Commits**: It saves the product and inventory separately. If the second save fails, you’d have a product without inventory, which is messy.
- **No Error Handling**: If the database fails (e.g., bad `warehouse_id`), it just crashes with no clear error message.
- **Price Issues**: Doesn’t check if `price` is a valid number or negative, which could break calculations.
- **Missing Warehouse Check**: Doesn’t verify if `warehouse_id` is real, which could cause database errors.

### Impact

- Missing inputs could crash the API, frustrating users.
- Duplicate SKUs would mix up products, breaking inventory tracking.
- Partial saves could leave the database in a weird state.
- No error messages make it hard for clients to know what went wrong.
- Bad prices or warehouse IDs could corrupt data or cause errors.

### Fixed Code

I rewrote the endpoint to handle these issues. I added checks for inputs, ensured SKU uniqueness, and made sure everything saves together.

```python
from flask import request, jsonify
from http import HTTPStatus
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    try:
        data = request.json
        if not data or not all(k in data for k in ['name', 'sku', 'price', 'warehouse_id', 'initial_quantity']):
            return jsonify({"error": "Missing fields"}), HTTPStatus.BAD_REQUEST

        if not isinstance(data['price'], (int, float)) or data['price'] < 0:
            return jsonify({"error": "Price must be a positive number"}), HTTPStatus.BAD_REQUEST
        if not isinstance(data['initial_quantity'], int) or data['initial_quantity'] < 0:
            return jsonify({"error": "Quantity must be a positive integer"}), HTTPStatus.BAD_REQUEST

        if Product.query.filter_by(sku=data['sku']).first():
            return jsonify({"error": "SKU already taken"}), HTTPStatus.CONFLICT

        if not Warehouse.query.get(data['warehouse_id']):
            return jsonify({"error": "Invalid warehouse ID"}), HTTPStatus.BAD_REQUEST

        # Save product and inventory together
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=float(data['price']),
            warehouse_id=data['warehouse_id']
        )
        db.session.add(product)
        db.session.flush()  # Get product ID without saving yet
        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=data['initial_quantity']
        )
        db.session.add(inventory)
        db.session.commit()

        return jsonify({"message": "Product added", "product_id": product.id}), HTTPStatus.CREATED

    except IntegrityError:
        db.session.rollback()
        return jsonify({"error": "Database issue, maybe duplicate data"}), HTTPStatus.CONFLICT
    except Exception:
        db.session.rollback()
        return jsonify({"error": "Something went wrong"}), HTTPStatus.INTERNAL_SERVER_ERROR
```

I used one commit to keep data consistent, checked the warehouse ID, and added error messages to make the API user-friendly.

## Part 2: Database Design

I designed a database to handle companies, warehouses, products, and suppliers, based on the requirements. Here’s the schema and my thinking.

### Schema

```sql
CREATE TABLE companies (
    company_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL
);

CREATE TABLE warehouses (
    warehouse_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    company_id INTEGER NOT NULL,
    name VARCHAR(255) NOT NULL,
    location VARCHAR(255),
    FOREIGN KEY (company_id) REFERENCES companies(company_id)
);

CREATE TABLE suppliers (
    supplier_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255)
);

CREATE TABLE products (
    product_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(50) NOT NULL UNIQUE,
    price DECIMAL(10, 2) NOT NULL,
    product_type VARCHAR(50),
    is_bundle BOOLEAN DEFAULT FALSE
);

CREATE TABLE inventory (
    inventory_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    product_id INTEGER NOT NULL,
    warehouse_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity >= 0),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(warehouse_id),
    UNIQUE (product_id, warehouse_id)
);

CREATE TABLE inventory_history (
    history_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    inventory_id INTEGER NOT NULL,
    quantity_change INTEGER NOT NULL,
    change_reason VARCHAR(255),
    change_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (inventory_id) REFERENCES inventory(inventory_id)
);

CREATE TABLE product_suppliers (
    product_id INTEGER NOT NULL,
    supplier_id INTEGER NOT NULL,
    PRIMARY KEY (product_id, supplier_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
);

CREATE TABLE bundle_components (
    bundle_id INTEGER NOT NULL,
    component_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (bundle_id, component_id),
    FOREIGN KEY (bundle_id) REFERENCES products(product_id),
    FOREIGN KEY (component_id) REFERENCES products(product_id)
);

CREATE TABLE sales (
    sale_id INTEGER PRIMARY KEY AUTO_INCREMENT,
    product_id INTEGER NOT NULL,
    warehouse_id INTEGER NOT NULL,
    quantity_sold INTEGER NOT NULL CHECK (quantity_sold > 0),
    sale_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(warehouse_id)
);
```

### Why I Designed It This Way

- **Tables**: Made separate tables for companies, warehouses, products, and suppliers to keep things organized. Added `inventory` to track stock per warehouse and `inventory_history` for changes.
- **Bundles**: Used `is_bundle` in `products` and a `bundle_components` table to handle products made of other products.
- **Sales**: Added a `sales` table to track recent sales for the low-stock alerts.
- **Constraints**: Added `UNIQUE` on `sku` and `inventory(product_id, warehouse_id)` to avoid duplicates. Used foreign keys to link tables properly.
- **Data Types**: Chose `DECIMAL(10,2)` for price to handle decimals and `TIMESTAMP` for tracking changes.

### Questions for the Team

- How do bundles work in inventory? Are their quantities separate or based on components?
- Are low-stock thresholds per product, type, or warehouse?
- What counts as “recent sales”? Last 30 days or something else?
- Do suppliers need more details, like phone numbers?
- Should `inventory_history` track who made changes?

## Part 3: Low-Stock Alerts API

I built an endpoint to show low-stock alerts for a company, including product and supplier details.

### Assumptions

- Low-stock thresholds depend on `product_type` (e.g., 20 for “standard”, 50 for “premium”).
- Recent sales means sales in the last 30 days.
- Days until stockout is calculated as current stock divided by average daily sales.

### Code

```python
from flask import jsonify, request
from http import HTTPStatus
from sqlalchemy import func
from datetime import datetime, timedelta

@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    try:
        if not Company.query.get(company_id):
            return jsonify({"error": "Company not found"}), HTTPStatus.NOT_FOUND

        thresholds = {'standard': 20, 'premium': 50}
        thirty_days_ago = datetime.utcnow() - timedelta(days=30)

        # Calculate average daily sales for products
        sales_data = db.session.query(
            Sales.product_id,
            Sales.warehouse_id,
            (func.sum(Sales.quantity_sold) / 30.0).label('avg_sales')
        ).filter(Sales.sale_date >= thirty_days_ago
        ).group_by(Sales.product_id, Sales.warehouse_id).subquery()

        alerts = db.session.query(
            Product.product_id,
            Product.name,
            Product.sku,
            Inventory.warehouse_id,
            Warehouse.name,
            Inventory.quantity,
            Product.product_type,
            Supplier.supplier_id,
            Supplier.name,
            Supplier.contact_email
        ).join(Inventory, Product.product_id == Inventory.product_id
        ).join(Warehouse, Inventory.warehouse_id == Warehouse.warehouse_id
        ).join(ProductSupplier, Product.product_id == ProductSupplier.product_id
        ).join(Supplier, ProductSupplier.supplier_id == Supplier.supplier_id
        ).join(sales_data,
               (sales_data.c.product_id == Product.product_id) &
               (sales_data.c.warehouse_id == Inventory.warehouse_id)
        ).filter(
            Warehouse.company_id == company_id,
            Product.is_bundle == False,
            Inventory.quantity < func.coalesce(thresholds.get(Product.product_type, 20), 20)
        ).all()

        result = {"alerts": [], "total_alerts": 0}
        for alert in alerts:
            avg_sales = next(
                (row.avg_sales for row in db.session.query(sales_data.c.avg_sales)
                 .filter(sales_data.c.product_id == alert.product_id,
                         sales_data.c.warehouse_id == alert.warehouse_id).all()), 1.0
            )
            days_left = round(alert.quantity / max(avg_sales, 0.1), 2)

            result["alerts"].append({
                "product_id": alert.product_id,
                "product_name": alert.name,
                "sku": alert.sku,
                "warehouse_id": alert.warehouse_id,
                "warehouse_name": alert.name,
                "current_stock": alert.quantity,
                "threshold": thresholds.get(alert.product_type, 20),
                "days_until_stockout": days_left,
                "supplier": {
                    "id": alert.supplier_id,
                    "name": alert.name,
                    "contact_email": alert.contact_email or "N/A"
                }
            })

        result["total_alerts"] = len(result["alerts"])
        return jsonify(result), HTTPStatus.OK

    except Exception:
        return jsonify({"error": "Something went wrong"}), HTTPStatus.INTERNAL_SERVER_ERROR
```

### How It Works

- Checks if the company exists.
- Uses a subquery to find average daily sales over 30 days.
- Joins tables to get products with low stock and recent sales.
- Calculates days until stockout as stock divided by sales rate.
- Handles cases like no alerts or missing supplier emails.

## Assumptions

- Database matches my schema from Part 2.
- Thresholds are per product type, defaulting to 20.
- Recent sales are within 30 days.
- Bundles aren’t included in alerts.
- Each product has at least one supplier.

## Final Thoughts

I tried to keep the code and schema practical for a small business. I’m ready to discuss why I made these choices and any trade-offs in the live session.