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
