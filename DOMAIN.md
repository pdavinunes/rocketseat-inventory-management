# Inventory Management 

## Entities 

### Product

- ID 
- Description 
- Size
- Color 
- Minimum threshold 

### Sale 

- ID 
- List of Itens 
- Value

### Item 

- ID 
- Product ID 
- Quantity
- Value 

### Alert 

- ID 
- Product

### Supplier

- ID 
- Name

### Purchase Order

- ID 
- Supplier
- Product 

## Use Cases 

- It should be able to create a product 
- It should be able to track an individual product 
- It should be able to define minimum threshold
- It should be able to receive alert by e-mail and system, when a product is running low
- It should be able to check sales and inventory history  
- It should be able to create and manage purchase orders 
- It should be able to integrate with supplier systems. 

