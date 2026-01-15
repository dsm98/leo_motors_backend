# Leo Motors Backend

This is the Node.js backend for the Leo Motors Flutter application, using **PostgreSQL**.

## Setup

1.  **Prerequisites**:

    - Node.js installed.
    - PostgreSQL installed and running.

2.  **Database Setup**:

    - Create a PostgreSQL database named `leomotors`.
    - You can use pgAdmin or the command line:
      ```sql
      CREATE DATABASE leomotors;
      ```

3.  **Install dependencies**:

    ```bash
    npm install
    ```

4.  **Set up environment variables**:

    - Create a `.env` file in the root of the `backend` folder.
    - Add the following (adjust username/password as needed):
      ```
      NODE_ENV=development
      PORT=5000
      POSTGRES_URI=postgres://postgres:password@localhost:5432/leomotors
      JWT_SECRET=your_jwt_secret_key
      ```

5.  **Run the server**:
    ```bash
    npm run dev
    ```
    The server will automatically sync the models and create the necessary tables in your PostgreSQL database.

## API Endpoints

- **Auth**:

  - `POST /api/auth/register`: Register a new user
  - `POST /api/auth/login`: Login user
  - `GET /api/auth/profile`: Get current user profile

- **Cars**:

  - `GET /api/cars`: Get all cars (supports pagination and keyword search)
  - `GET /api/cars/:id`: Get single car details
  - `POST /api/cars`: Create a new car listing (Requires Auth)

- **Services**:
  - `POST /api/services/photography`: Request photography service (Requires Auth)
  - `GET /api/services/photography`: Get all requests (Requires Auth/Admin)

## Phase II Notes

For Phase II (Parts & Services), we will need to add:

- `Part` model with compatibility fields (make, model, year range).
- `Inventory` management logic.
- Enhanced search for parts compatibility.
