# Products API Testing

## Test Case 001: Retrieve All Products

**Test Case ID:** TC_PROD_001

**Module:** Products

**Test Type:** Positive Testing

**HTTP Method:** GET

**Endpoint:** https://dummyjson.com/products

### Objective
To verify that the API successfully retrieves a list of products.

### Preconditions
- Internet connection is available.
- Postman is installed.
- API endpoint is accessible.

---

## Test Case 002: Retrieve a Single Product

**Test Case ID:** TC_PROD_002

**Module:** Products

**Test Type:** Positive Testing

**HTTP Method:** GET

**Endpoint:** https://dummyjson.com/products/1

### Objective
To verify that the API retrieves the details of a specific product using its ID.

### Preconditions
- Internet connection is available.
- Postman is installed.
- The product ID exists.

### Test Steps
1. Open Postman.
2. Create a new GET request.
3. Enter the endpoint.
4. Click Send.
5. Inspect the response status code and response body.

### Expected Result
- The API should return HTTP status 200 OK.
- The response should contain details of the requested product.
- The returned product ID should be 1.
- Product details such as title and price should be displayed.

### Actual Result
To be filled after execution.

### Test Status
Not Executed.

### Remarks
Verify that the returned product ID matches the requested ID.

### Test Steps
1. Open Postman.
2. Create a new GET request.
3. Enter the endpoint.
4. Click Send.
5. Inspect the response status code and response body.

### Expected Result
- The API should return HTTP status 200 OK.
- The response should contain a list of products.
- Each product should contain relevant details such as ID, title and price.

### Actual Result
API returned the details of one product with HTTP status 200 OK

### Test Status
pass

### Remarks
Initial GET request executed successfully.

---

## Test Case 003: Search for a Product

**Test Case ID:** TC_PROD_003

**Module:** Products

**Test Type:** Positive Testing

**HTTP Method:** GET

**Endpoint:** https://dummyjson.com/products/search?q=phone

### Objective
To verify that the API can search for products using a specified keyword.

### Preconditions
- Internet connection is available.
- Postman is installed.
- Products API endpoint is accessible.

### Test Steps
1. Open Postman.
2. Create a new GET request.
3. Enter the search endpoint.
4. Use `phone` as the search keyword.
5. Click Send.
6. Inspect the response status code and response body.
7. Verify the products returned by the search.

### Expected Result
- The API should return HTTP status 200 OK.
- The response should contain a products array.
- Products related to the search keyword should be returned.
- The response should contain relevant product information such as ID, title and price.

### Actual Result
The API returned multiple phone-related products, including phone cases, chargers, earpods, screen protectors, selfie lamps and selfie sticks.

### Test Status
PASS (subject to confirming the response structure and product details).

### Remarks
The search returned phone-related accessories matching the search keyword. No error was observed during execution.

---

## Test Case 004: Search for a Non-existent Product

**Test Case ID:** TC_PROD_004

**Module:** Products

**Test Type:** Negative Testing

**HTTP Method:** GET

**Endpoint:** https://dummyjson.com/products/search?q=xyznonexistent123

### Objective
To verify how the API responds when a user searches for a product that does not exist.

### Preconditions
- Internet connection is available.
- Postman is installed.
- Products API endpoint is accessible.

### Test Steps
1. Open Postman.
2. Create a new GET request.
3. Enter the search endpoint.
4. Use `xyznonexistent123` as the search keyword.
5. Click Send.
6. Inspect the response status code and response body.

### Expected Result
- The API should return HTTP status 200 OK.
- The products array should be empty.
- The total number of matching products should be 0.
- The API should process the request without errors.

### Actual Result
The API returned HTTP status 200 OK with an empty products array, total of 0, skip of 0 and limit of 0.

### Test Status
PASS

### Remarks
The API successfully processed the search request and returned no matching products, as expected.

---

## Test Case 005: Sort Products by Price in Ascending Order

**Test Case ID:** TC_PROD_005 
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products?sortBy=price&order=asc`

### Objective
Verify that products can be sorted by price in ascending order.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that product prices are arranged from lowest to highest.

### Expected Result
- The API should return a successful response.
- The response should contain product records.
- Product prices should be arranged in ascending order.

### Actual Result
- The API returned 200 OK.
- Products were returned successfully.
- Product prices were arranged from lowest to highest.

### Test Status
**PASS**

### Remarks
The sorting functionality worked as expected.

---

## Test Case 006: Sort Products by Price in Descending Order

**Test Case ID:** TC_PROD_006  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products?sortBy=price&order=desc`

### Objective
Verify that products can be sorted by price in descending order.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that product prices are arranged from highest to lowest.

### Expected Result
- The API should return a successful response.
- Products should be returned successfully.
- Product prices should be arranged in descending order.

### Actual Result
- The API returned 200 OK.
- Products were returned successfully.
- Product prices were arranged from highest to lowest.

### Test Status
**PASS**

### Remarks
The descending price sorting functionality worked as expected.

---

## Test Case 007: Limit the Number of Products Returned

**Test Case ID:** TC_PROD_007  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products?limit=5`

### Objective
Verify that the API can limit the number of products returned in a response.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Count the products returned in the response.

### Expected Result
- The API should return 200 OK.
- Exactly five products should be returned.

### Actual Result
- The API returned 200 OK.
- Exactly five products were returned.

### Test Status
**PASS**

### Remarks
The limit parameter worked as expected.

---

## Test Case 008: Test Product Pagination Using Skip

**Test Case ID:** TC_PROD_008  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products?limit=5&skip=5`

### Objective
Verify that the API can skip a specified number of products and return the next set of products.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify the number of products returned.
7. Check the ID of the first returned product.

### Expected Result
- The API should return 200 OK.
- Exactly five products should be returned.
- The first returned product should have ID 6.

### Actual Result
- The API returned 200 OK.
- Five products were returned.
- The first returned product had ID 6.

### Test Status
**PASS**

### Remarks
The skip and limit parameters worked as expected.

---

## Test Case 009: Search Products with a Result Limit

---

## Test Case 011: Filter Products by Last Modified Date

**Test Case ID:** TC_PROD_011  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products?modifiedAfter=2026-06-01T00:00:00Z&select=title,meta`

### Objective
Verify that the API returns products modified after a specified date.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Locate the `meta.updatedAt` field.
7. Verify that returned products have modification dates later than June 1, 2026.

### Expected Result
- The API should return 200 OK.
- The response should contain product metadata.
- All returned products should have an `updatedAt` date later than the specified date.

### Actual Result
- The API returned 200 OK.
- The `meta.updatedAt` field was present.
- Products modified after June 1, 2026, were returned.

### Test Status
**PASS**

### Remarks
The modifiedAfter date filter worked as expected.

**Test Case ID:** TC_PROD_009  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products/search?q=phone&limit=3`

### Objective
Verify that the API can search for products and limit the number of matching results returned.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that the returned products match the search term.
7. Count the products returned.

### Expected Result
- The API should return 200 OK.
- Products matching the search term should be returned.
- A maximum of three products should be returned.

### Actual Result
- The API returned 200 OK.
- Three phone-related products were returned.

### Test Status
**PASS**

### Remarks
The search and limit parameters worked as expected.

---

## Test Case 010: Verify Total Number of Products

**Test Case ID:** TC_PROD_010  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products`

### Objective
Verify that the API returns the total number of products available.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Locate the `total` field in the response body.

### Expected Result
- The API should return 200 OK.
- The response should contain a `total` field.
- The total should be 194 for the current DummyJSON dataset.

### Actual Result
- The API returned 200 OK.
- The response contained a `total` field with a value of 194.

### Test Status
**PASS**

### Remarks
The API returned the total product count successfully.

---

## Test Case 012: Filter Products by Last Modified Date (Before)

**Test Case ID:** TC_PROD_012  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products?modifiedBefore=2026-06-01T00:00:00Z&select=title,meta`

### Objective
Verify that the API returns products modified before a specified date.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Locate the `meta.updatedAt` field.
7. Verify that returned products have modification dates earlier than June 1, 2026.

### Expected Result
- The API should return 200 OK.
- The response should contain product metadata.
- All returned products should have an `updatedAt` date earlier than the specified date.

### Actual Result
- The API returned 200 OK.
- Products modified before June 1, 2026, were returned.

### Test Status
**PASS**

### Remarks
The modifiedBefore date filter worked as expected.

---

## Test Case 013: Get All Product Categories

**Test Case ID:** TC_PROD_013  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products/categories`

### Objective
Verify that the API returns all available product categories.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Count the categories returned.
7. Verify that each category contains `slug`, `name`, and `url`.

### Expected Result
- The API should return 200 OK.
- The response should contain a list of product categories.
- Each category should contain the expected fields.

### Actual Result
- The API returned 200 OK.
- A total of 24 categories were returned.
- The expected category fields were present.

### Test Status
**PASS**

### Remarks
The API successfully returned the product categories.

---

## Test Case 014: Get Product Category List

**Test Case ID:** TC_PROD_014  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products/category-list`

### Objective
Verify that the API returns a list of available product category names.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that the response contains a list of category names.

### Expected Result
- The API should return 200 OK.
- The response should contain a list of category names as strings.

### Actual Result
- The API returned 200 OK.
- Category names were returned successfully in a list.

### Test Status
**PASS**

### Remarks
The category-list endpoint worked as expected.

---

## Test Case 015: Get Products by Category

**Test Case ID:** TC_PROD_015  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products/category/smartphones`

### Objective
Verify that the API returns products belonging to a selected category.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Test Steps
1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Count the products returned.
7. Verify that each product belongs to the smartphones category.

### Expected Result
- The API should return 200 OK.
- Products belonging to the smartphones category should be returned.
- Each returned product should have `smartphones` as its category.

### Actual Result
- The API returned 200 OK.
- 16 products were returned.
- All returned products belonged to the smartphones category.

### Test Status
**PASS**

### Remarks
The category filtering functionality worked as expected.

---

## Test Case 016: Add a New Product

**Test Case ID:** TC_PROD_016  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** POST  
**Endpoint:** `https://dummyjson.com/products/add`

### Objective
Verify that the API can create a new product using the supplied request body.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.

### Request Body
```json
{
  "title": "QA Testing Practice Phone",
  "description": "A sample product created for API testing practice",
  "price": 499,
  "category": "smartphones"
}
```

### Test Steps
1. Open Postman.
2. Select POST as the HTTP method.
3. Enter the endpoint.
4. Open the Body tab.
5. Select raw and choose JSON.
6. Enter the request body.
7. Click Send.
8. Verify the response status code and returned product details.

### Expected Result
- The API should return 201 Created.
- A new product ID should be assigned.
- The returned product should contain the supplied title, price, and category.

### Actual Result
- The API returned 201 Created.
- Product ID 195 was assigned.
- The title, price, and category matched the request body.

### Test Status
**PASS**

### Remarks
The API successfully simulated product creation. DummyJSON does not permanently save the new product.

---

## Test Case 017: Update an Existing Product

**Test Case ID:** TC_PROD_017  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** PUT  
**Endpoint:** `https://dummyjson.com/products/1`

### Objective
Verify that the API can update an existing product using the PUT method.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.
- Product ID 1 exists in the practice dataset.

### Request Body
```json
{
  "title": "Updated QA Testing Product",
  "price": 750,
  "description": "Product updated during API testing practice"
}
```

### Test Steps
1. Open Postman.
2. Select PUT as the HTTP method.
3. Enter the endpoint.
4. Open the Body tab.
5. Select raw and choose JSON.
6. Enter the request body.
7. Click Send.
8. Verify the response status code.
9. Check the returned product ID and updated fields.

### Expected Result
- The API should return 200 OK.
- The response should contain product ID 1.
- The returned title, price, and description should match the request body.

### Actual Result
- The API returned 200 OK.
- Product ID 1 was returned.
- The title, price, and description matched the request body.

### Test Status
**PASS**

### Remarks
The API successfully simulated a product update. The changes are not permanently saved in DummyJSON.

---

## Test Case 018: Partially Update a Product

**Test Case ID:** TC_PROD_018  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** PATCH  
**Endpoint:** `https://dummyjson.com/products/1`

### Objective
Verify that the API can update a specific product field without submitting the entire product object.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.
- Product ID 1 exists in the practice dataset.

### Request Body
```json
{
  "price": 850
}
```

### Test Steps
1. Open Postman.
2. Select PATCH as the HTTP method.
3. Enter the endpoint.
4. Open the Body tab.
5. Select raw and choose JSON.
6. Enter the request body containing only the price field.
7. Click Send.
8. Verify the response status code.
9. Check that the returned product has the updated price.

### Expected Result
- The API should return 200 OK.
- Product ID 1 should be returned.
- The product price should be updated to 850.

### Actual Result
- The API returned 200 OK.
- The product price was updated to 850.

### Test Status
**PASS**

### Remarks
The API successfully simulated a partial product update. Changes are not permanently saved in DummyJSON.

---

## Test Case 019: Delete an Existing Product

**Test Case ID:** TC_PROD_019  
**Module:** Products  
**Test Type:** Positive Testing  
**HTTP Method:** DELETE  
**Endpoint:** `https://dummyjson.com/products/1`

### Objective
Verify that the API can delete an existing product.

### Preconditions
- Postman is installed and accessible.
- DummyJSON API is available.
- Product ID 1 exists in the practice dataset.

### Test Steps
1. Open Postman.
2. Select DELETE as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify the returned product ID.
7. Check that `isDeleted` is set to true.

### Expected Result
- The API should return 200 OK.
- The response should contain the deleted product details.
- The `isDeleted` field should be true.

### Actual Result
- The API returned 200 OK.
- The response contained the product details.
- The `isDeleted` field was true.

### Test Status
**PASS**

### Remarks
The API successfully simulated product deletion. The product is not permanently removed from DummyJSON's stored dataset.


## Test Case 020: Retrieve a Non-Existent Product

**Test Case ID:** TC_PROD_020  
**Module:** Products  
**Test Type:** Negative Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products/99999`

### Objective

Verify that the API returns an appropriate error when a user attempts to retrieve a product that does not exist.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.
- Product ID 99999 does not exist in the practice dataset.

### Test Steps

1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify that the response contains an appropriate error message.

### Expected Result

- The API should return 404 Not Found.
- The response body should contain a product-not-found error message.

### Actual Result

- The API returned 404 Not Found.
- The response body contained a product-not-found error message.

### Test Status

**PASS**

### Remarks

The API correctly handled the request for a non-existent product by returning a 404 Not Found response.

---

## Test Case 021: Retrieve Products from a Non-Existent Category

**Test Case ID:** TC_PROD_021  
**Module:** Products  
**Test Type:** Negative Testing  
**HTTP Method:** GET  
**Endpoint:** `https://dummyjson.com/products/category/nonexistent-category`

### Objective

Verify how the API responds when a user requests products from a category that does not exist.

### Preconditions

- Postman is installed and accessible.
- DummyJSON API is available.
- The requested category does not exist in the practice dataset.

### Test Steps

1. Open Postman.
2. Select GET as the HTTP method.
3. Enter the endpoint.
4. Click Send.
5. Check the response status code.
6. Verify the response body.
7. Confirm that the products array is empty.

### Expected Result

- The API should return 200 OK.
- The response should contain an empty products array.
- The total should be 0.

### Actual Result

- The API returned 200 OK.
- The products array was empty.
- The total was 0.

### Test Status

**PASS**

### Remarks

The API successfully processed the request and returned an empty result because the requested category had no matching products.
