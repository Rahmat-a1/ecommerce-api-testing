---

## Test Case 001: Retrieve All Carts

**Test Case ID:** TC_CART_001  
**Module:** Cart  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/carts`

### Objective

Verify that the API successfully retrieves all available carts.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps

1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that the response contains a `carts` array.
7. Check the value of the `total` field.

### Expected Result

- The API should return 200 OK.
- The response should contain a `carts` array.
- The total field should indicate the number of available carts.

### Actual Result

- The API returned 200 OK.
- The response contained a `carts` array.
- The total field showed 208.

### Test Status

**PASS**

### Remarks

The API successfully retrieved the available carts.


## Test Case 002: Retrieve a Single Cart

**Test Case ID:** TC_CART_002  
**Module:** Cart  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/carts/1`

### Objective

Verify that the API successfully retrieves a specific cart using its ID.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.
- Cart ID 1 exists in the practice dataset.

### Test Steps

1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that the returned cart ID is 1.
7. Confirm that the response contains a `products` array.

### Expected Result

- The API should return 200 OK.
- The response should contain cart ID 1.
- The response should contain a `products` array.

### Actual Result

- The API returned 200 OK.
- The returned cart ID was 1.
- The response contained a `products` array.

### Test Status

**PASS**

### Remarks

The API successfully retrieved the requested cart and returned its associated product information.

## Test Case 003: Retrieve Carts by User

**Test Case ID:** TC_CART_003  
**Module:** Cart  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/carts/user/1`

### Objective

Verify that the API successfully retrieves carts belonging to a specific user.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.
- User ID 1 exists in the practice dataset.

### Test Steps

1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that the response contains a `carts` array.
7. Confirm that the returned cart information has `userId: 1`.

### Expected Result

- The API should return 200 OK.
- The response should contain a `carts` array.
- The returned carts should belong to user ID 1.

### Actual Result

- The API returned 200 OK.
- The response contained a `carts` array.
- The returned cart information showed user ID 1.

### Test Status

**PASS**

### Remarks

The API successfully retrieved carts associated with the specified user.

## Test Case 004: Add a New Cart

**Test Case ID:** TC_CART_004  
**Module:** Cart  
**Test Type:** Positive Testing  
**HTTP Method:** POST  
**Endpoint:** `https://dummyjson.com/carts/add`

### Objective

Verify that the API successfully creates a new cart with the specified user and product details.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.
- User ID 1 exists in the practice dataset.
- The specified product IDs exist in the practice dataset.

### Test Steps

1. Open Postman.
2. Select POST as the HTTP method.
3. Enter the endpoint.
4. Select Body → raw → JSON.
5. Enter the request body containing user ID, product IDs, and quantities.
6. Click Send.
7. Check the response status code.
8. Verify the returned cart ID.
9. Confirm that both products and their quantities match the request.

### Expected Result

- The API should return 201 Created.
- The response should contain a newly created cart ID.
- The response should contain both requested products.
- The product quantities should match the submitted values.

### Actual Result

- The API returned 201 Created.
- The returned cart ID was 209.
- The response contained both products with the correct quantities.

### Test Status

**PASS**

### Remarks

The API successfully simulated the creation of a new cart. The new cart is not permanently stored in DummyJSON's dataset.

## Test Case 005: Update an Existing Cart

**Test Case ID:** TC_CART_005  
**Module:** Cart  
**Test Type:** Positive Testing  
**HTTP Method:** PUT  
**Endpoint:** `https://dummyjson.com/carts/1`

### Objective

Verify that the API successfully updates an existing cart with the submitted product details.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.
- Cart ID 1 exists in the practice dataset.

### Test Steps

1. Open Postman.
2. Select PUT as the HTTP method.
3. Enter the endpoint.
4. Select Body → raw → JSON.
5. Enter the updated cart details.
6. Click Send.
7. Check the response status code.
8. Verify that the returned cart ID is 1.
9. Confirm that the returned products and quantities match the request body.

### Expected Result

- The API should return 200 OK.
- The response should contain cart ID 1.
- The returned product details and quantities should match the submitted data.

### Actual Result

- The API returned 200 OK.
- The returned cart ID was 1.
- The products and quantities matched the request body.

### Test Status

**PASS**

### Remarks

The API successfully simulated updating the existing cart. Changes are not permanently saved in DummyJSON's dataset.
