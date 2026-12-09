# PharmaCare — Online Pharmacy Management System

PharmaCare is a web-based pharmacy management project built with PHP, MySQL, HTML, and CSS. It provides a simple interface for browsing medicines and managing pharmacy operations.

The project brings together customer-facing pages and administrative features for handling medicines, inventory, employees, and orders.

## Features

- **Medicine Catalog:** Browse and view available medicines, prices, descriptions, and quantities.
- **Shopping Cart:** Manage selected products and calculate the total order price.
- **User Authentication:** Login and registration pages.
- **Admin Dashboard:** Access administrative interfaces for pharmacy operations.
- **Inventory Management:** View, add, edit, and delete medicine records.
- **Order Management:** View customer orders, product IDs, and order totals.
- **Employee Management:** Interface for adding employee records.
- **Database Integration:** Store and retrieve application data using MySQL.

## Technologies Used

- PHP
- MySQL
- HTML5
- CSS3
- Apache (for local development)

## Application Preview

### Home Page

The main landing page provides navigation to the medicine catalog, shopping cart, and login page, along with a search interface.

![Home Page](./home-page.png)

### Login Page

The user authentication interface provides email and password fields and access to the registration page.

![Login Page](./login-page.png)

### Medicine Catalog

The medicine catalog displays product images, descriptions, available quantities, and prices.

![Medicine Catalog](./medicine-catalog.png)

### Shopping Cart

The shopping cart displays selected products, quantities, individual prices, and the calculated total order amount.

![Shopping Cart](./shopping-cart.png)

### Inventory Management

The inventory management interface displays medicine records, stock quantities, prices, and available controls for adding, editing, and deleting records.

![Inventory Management](./inventory-management.png)

### Order Management

The administrative orders interface displays recorded orders, associated users, product identifiers, order totals, and the total number of orders.

![Order Management](./orders-management.png)

## Project Structure

```text
pharmacare-pharmacy-management-system/
├── admin/
├── backend/
├── css/
├── images/
├── inventory/
├── cart.html
├── index.html
├── login.php
├── medicines.html
├── register.php
├── success.html
├── pharmacy.sql
├── home-page.png
├── login-page.png
├── medicine-catalog.png
├── shopping-cart.png
├── inventory-management.png
├── orders-management.png
├── README.md
└── .gitignore
```

## Getting Started

### Prerequisites

Before running the project, make sure you have installed:

- XAMPP or another local PHP development environment
- PHP
- MySQL or MariaDB
- A web browser

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Belalzz20/pharmacare-pharmacy-management-system.git
```

**2. Move the project into your web server directory**

For XAMPP, place the project folder inside:

```text
C:\xampp\htdocs\
```

**3. Start the required services**

Open the XAMPP Control Panel and start Apache and MySQL.

**4. Create the database**

Open phpMyAdmin at:

```text
http://localhost/phpmyadmin
```

Create the database using the name expected by the application's database connection settings, then import the project's `pharmacy.sql` file.

**5. Configure the database connection**

Locate the PHP file responsible for connecting to MySQL. Update the database host, database name, username, and password to match your local environment.

**6. Run the application**

Open the project in your browser:

```text
http://localhost/pharmacare-pharmacy-management-system/
```

If the application uses a different entry page or directory structure, open the appropriate page based on the project configuration.

## Database

The project uses MySQL to store application data, including information related to medicines, users, employees, inventory, and orders.

The `pharmacy.sql` file provides the database structure and any included sample data.

## Learning Objectives

This project was developed to practice practical web development and database management concepts, including:

- Frontend and backend integration.
- PHP server-side programming.
- MySQL database management.
- CRUD operations.
- User authentication.
- Administrative dashboard development.
- Inventory and order management.

## Security and Limitations

This project is an academic prototype intended for learning and development, not a production-ready pharmacy platform.

Before any production use, the following areas require further review and improvement:

- Authentication and access controls.
- Individual employee credentials instead of shared passwords.
- Secure password hashing and storage.
- SQL queries and input validation.
- Protection of personal and sensitive data.

Do not publish real user data, passwords, or database credentials.

The application screenshots demonstrate the available interfaces but do not constitute comprehensive functional or security testing.

## Future Improvements

- Improve the user interface and responsive design.
- Add stronger authentication and security protections.
- Improve medicine search and filtering.
- Enhance inventory and order tracking.
- Improve employee account management.
- Add automated tests and clearer deployment instructions.

## Author

**Belal Hesham**

GitHub: [@Belalzz20](https://github.com/Belalzz20)

---

This project was developed as a practical web development project using PHP and MySQL.
