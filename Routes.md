## API ROUTES
Please note that all routes in this API should be called with the `/api` prefix before the endpoint:
```
POST http://localhost:3000/api/auth/signup (editar con nuesto LocalHost)
```
### AUTHENTICATION ENDPOINTS
METHOD | URL                | What does it do
-------|--------------------|---------------------------------
POST   | `auth/signup`  | Create a new account
POST   | `auth/login`   | Authenticates a user

### USERS ENDPOINTS
METHOD | URL                    | What does it do
-------|------------------------|---------------------------------
GET    | `/:userID`             | Get User By Id
DELETE | `/:userID`             | Delete User By Id
PUT    | `/:userID`             | Update User By Id
POST   | `/:userID/:productId`  | (Authenticated) Add Product By Id (Bought)
GET    | `/`                    | Get All Bought Products

### PRODUCTS ENDPOINTS 
All these endpoints require a `token` to be sent within the HTTP Headers.
METHOD | URL                     | What does it do
-------|-------------------------|---------------------------------
POST   | `/`                     | Search Products by categories or product name
