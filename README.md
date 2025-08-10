# Online Shopping Application - Java JDBC

## 1. Project Information
This is a console-based **Online Shopping Application** built with **Java** and **JDBC**. It simulates an e-commerce environment where admins can manage products and customers can browse products, add to cart, and place orders. The system connects to a MySQL database for persistent storage.

**Features:**
- Admin login to manage product catalog.
- Customer registration and login.
- View products, add to cart, place orders.
- View order history.
- Database integration via JDBC.

**Technologies Used:**
- Java 8+
- JDBC (Java Database Connectivity)
- MySQL
- Console-based UI

---

## 2. File Descriptions

**Package: `com.tns.onlineshopping.application`**
- `OnlineShopping.java` → Main class with `main()` method. Displays menus and controls the application flow.

**Package: `com.tns.onlineshopping.entities`**
- `Admin.java` → Entity class representing admin users.
- `Customer.java` → Entity class representing customers.
- `Order.java` → Entity class representing orders.
- `Product.java` → Entity class representing products.
- `ProductQuantityPair.java` → Helper class to store product and quantity.
- `ShoppingCart.java` → Represents a shopping cart for a customer.
- `User.java` → Base class for `Admin` and `Customer`.

**Package: `com.tns.onlineshopping.services`**
- `AdminService.java` → Handles admin operations like adding/removing products.
- `CustomerService.java` → Handles customer operations like browsing products, managing cart, placing orders.
- `OrderService.java` → Handles order placement and retrieval.
- `ProductService.java` → Handles product listing, adding, updating, and deleting.

**Package: `com.tns.onlineshopping.util`**
- `DBConnection.java` → Utility class for establishing database connections.

---

## 3. How to Run the Code

### Prerequisites
1. Install **Java JDK 8+**
2. Install **MySQL Server**
3. Download **MySQL JDBC Driver** (`mysql-connector-j-8.x.x.jar`)

### Steps
1. Create MySQL database and tables using the provided SQL script.
2. Place the JDBC driver JAR inside a `lib/` folder in your project.
3. Update `DBConnection.java` with your MySQL credentials.
4. Compile:
   ```bash
   javac -cp "lib/mysql-connector-j-8.x.x.jar" -d bin src/com/tns/onlineshopping/**/*.java
   ```
5. Run:
   ```bash
   java -cp "bin;lib/mysql-connector-j-8.x.x.jar" com.tns.onlineshopping.application.OnlineShopping
   ```
   *(On Mac/Linux, replace `;` with `:` in the `-cp` path)*

---

## 4. Suggestions
- Convert to a **Maven project** for easier dependency management.
- Add **exception handling** for more robust user input.
- Extend features with product search, payment simulation, and discount codes.
- Migrate to a GUI (JavaFX/Swing) or a web application.

---
**Author:** Saurabh Gunjal

