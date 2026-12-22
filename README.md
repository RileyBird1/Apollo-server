# Apollo IMS — Backend API

The backend API for **Apollo IMS (Inventory Management System)**, a full-stack application developed to manage inventory items and supplier records.

Built with **Node.js, Express, and MongoDB**, this RESTful API provides endpoints for creating, retrieving, updating, and deleting inventory records, as well as managing supplier information.

The backend uses Mongoose for MongoDB integration and includes request validation, error-handling middleware, and automated API tests.

## Features

### Inventory Management
- Create inventory records with automatically generated item IDs.
- Retrieve all inventory items.
- Search for an inventory item by its ID.
- Update inventory information.
- Delete inventory records.
- Track item details, including category, supplier, name, description, quantity, and price.
- Automatically record creation and modification dates.

### Supplier Management
- Create supplier records.
- Retrieve all suppliers.
- Search for suppliers by supplier ID.
- Delete suppliers by supplier ID or MongoDB document ID.
- Handle cases where multiple suppliers share the same supplier ID.

### API and Backend
- RESTful API architecture using Express.js.
- MongoDB database integration through Mongoose.
- Request validation using AJV.
- Centralized 404 and error-handling middleware.
- Cross-Origin Resource Sharing (CORS) configuration.
- Automated endpoint testing with Jest and Supertest.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| AJV | JSON schema validation |
| Jest | Automated testing |
| Supertest | HTTP endpoint testing |
| Nodemon | Development server |

## Application Architecture

The backend follows a modular structure that separates application configuration, database models, and API routes.

```text
Apollo-server/
├── bin/
│   └── www
├── src/
│   ├── models/
│   │   ├── inventory.js
│   │   ├── supplier.js
│   │   └── category.js
│   ├── routes/
│   │   ├── inventory/
│   │   │   └── index.js
│   │   ├── supplier/
│   │   │   └── index.js
│   │   └── index.js
│   ├── app.js
│   └── error-handler.js
├── test/
│   ├── routes/
│   │   ├── inventory/
│   │   └── supplier/
│   └── app.spec.js
├── package.json
└── README.md
```

## API Endpoints

The API is organized under the `/api` base path.

### Inventory Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/inventory` | Retrieve all inventory items |
| GET | `/api/inventory/:itemId` | Retrieve an inventory item by ID |
| POST | `/api/inventory` | Create an inventory item |
| PATCH | `/api/inventory/:itemId` | Update an inventory item |
| DELETE | `/api/inventory/:itemId` | Delete an inventory item |

**Example inventory request body:**

```json
{
  "categoryId": 2,
  "supplierId": 1,
  "name": "Water Boiler",
  "description": "Commercial water boiler",
  "quantity": 10,
  "price": 99.99
}
```

The backend generates the inventory item's `itemId` using a MongoDB counter rather than relying on the client to supply it.

### Supplier Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/supplier` | Retrieve all suppliers |
| GET | `/api/supplier/:supplierId` | Retrieve a supplier by ID |
| POST | `/api/supplier` | Create a supplier |
| DELETE | `/api/supplier/:supplierId` | Delete a supplier by ID |

**Example supplier request body:**

```json
{
  "supplierId": 1,
  "supplierName": "ABC Supplies",
  "contactInformation": "contact@example.com",
  "address": "123 Main Street"
}
```

The supplier deletion endpoint can also accept a MongoDB `_id` in the request body to identify a specific supplier document.

## Database Models

The application includes three Mongoose models:

- **Inventory:** Stores inventory item IDs, category and supplier references, names, descriptions, quantities, prices, and timestamps.
- **Supplier:** Stores supplier IDs, names, contact information, addresses, and timestamps.
- **Category:** Defines a category ID, category name, description, and timestamps.

The inventory model uses a separate counter collection to generate sequential item IDs.

## Getting Started

### Prerequisites

- Node.js 24.2 or later
- npm 11.3 or later
- MongoDB database
- Git

### 1. Clone the repository

```bash
git clone https://github.com/RileyBird1/Apollo-server.git
cd Apollo-server
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure database environment variables

Provide the MongoDB connection string and database name through environment variables.

For example, in a macOS or Linux terminal:

```bash
export MONGO_URI="your-mongodb-connection-string"
export DB_NAME="Apollo"
```

Do not commit database credentials or connection strings to the repository.

### 4. Start the development server

```bash
npm run dev
```

The API runs on port `3000` by default.

The port can be changed using the `PORT` environment variable.

## Running Tests

Run the automated test suite with:

```bash
npm test
```

The project uses Jest and Supertest to test API behavior, including successful requests, validation errors, missing records, and server errors.

## Related Project

**Apollo IMS Client:** [https://github.com/RileyBird1/Apollo-client](https://github.com/RileyBird1/Apollo-client)

The Angular frontend communicates with this Express backend to provide the inventory and supplier management interface.

## Authors

- **Dagmawi Megra** — [GitHub](https://github.com/CODA29)
- **Riley Bird** — [GitHub](https://github.com/RileyBird1)

## Acknowledgments

Developed as part of Mastering the MEAN stack bootcamp at Bellevue University.
