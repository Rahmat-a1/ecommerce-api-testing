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
