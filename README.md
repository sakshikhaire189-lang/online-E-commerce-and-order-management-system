# project name:
## online E-commerce and order management system


# Introduction:
The E-commerce and order management system is a web-based application where customer can search products and add items to their shopping carts, make payment and track their order.

## Stakeholders:
1. Customer
2. Admin
3. Supplier
4. Development Team
5. System Tester

## User Story
| ID | User Story |
| US-1 | As a customer, I want to register on the system so that I can order products. | 
| US-2 | As a customer, I want to add and remove items from my shopping cart, so that I can manage my order before checkout. |
| US-3 | As a customer, I want to make secure online payments, so that I can complete my purchase safely. |
| US-4 | As a customer, I want to track my orders, so that I can know the current delivery status. |
| US-5 | As a store admin, I want to add, edit and delete product listings, so that I can manage the product catalog. |
| US-6 | As a store admin, I want to receive low-stock alerts, so that I can restock products on time. |
| US-7 | As a customer, I want to give product ratings and reviews, so that I can share my shopping experience with others. |
| US-8 | As a customer, I want to request returns and refunds within 7 days of delivery, so that I can get a refund for defective products. |

## Acceptance Criteria
### US-01: Search and Filter products.
Given: The customer is on the Home page.
When: The customer enters a product name in the search box 
Then: The system displays matching products
### US-02:Shopping cart management 
Given: A customer is viewing an available product
When: The customer clicks the add to cart button
Then: The product is added to the shopping cart and the cart count is updated
### US-03: Secure online payment 
Given: A customer has added products to the cart
When: The customer selects a payment method and completes the payment
Then: The system confirms the order and generates an order id
### US-04: Order Tracking
Given: A customer has successfully placed an order 
When: The customer opens the my orders page
Then: The system displays the current order status and expected delivery date
### US-05: Manage product listing 
Given: A store admin is logged into the admin dashboard
When: The admin adds a new product with valid details
Then: The product is saved and displayed in the product catalog
### US-06: Low-stock alerts
Given: A product has a minimum stock limit of 5 unit
When: The product stock becomes less than 5 units 
Then: The system sends a low-stock notification to the store admin
### US-07: Product rating and reviews
Given: A customer has purchase and receieved a product 
When: The customer submits a rating and review
Then: The system save and displays the review
### US-08: Return and refund
Given: A customer has received a product with in the last 7 days
When: The customer submits a valid return request 
Then: The system register the return request and displays its status

## Definition of ready(DoR)
- Description is clear
- Story is estimated
- Dependencies are identified
- Story is prioritized

  ## Definition of done(DoD)
  - Coding is completed
  - code is reviewed
  - unit testing is completed
  -  quality testing is passed
  -  documentation is updated
  -   feature is deployed to staging

