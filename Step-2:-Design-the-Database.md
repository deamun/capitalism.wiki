# Designing the Database
The information provided in the Project Objectives states that the API should be able to:
- Allow users to register and log in via the API
- Allow CRUD operations on products
- Allow CRUD operations on user accounts
- Allow CRUD operations on user carts
- Allow a user to place an order
- Allow CRUD operations on orders

## Entities
From this information, a few things can be deduced about the requirements for the database. The first step is to identify the entities that will exist and add them to an ERD:
- Users
- Products
- Orders
- Carts

As this is an e-commerce API, it is reasonable to assume that customer's will be ordering products to be delivered. In this case, they would need to provide a billing and/or shipping _Address_, so this could be added as an additional entity on the ERD.

## Relationships
The next step involves setting out some of the 'business rules' that exist within the structure of the database in order to identify the relationships between the entities.

- Users/Orders
  - Each user may place one, or many orders.
  - Each order is placed by one user.
- Users/Addresses
  - Each user must have one, or many addresses.
  - Each address may belong to one, or many users.
- Users/Carts
  - Each user may create one, or many carts.
  - Each cart must be created by one user.
- Carts/Orders
  - Each cart may belong to one order.
  - Each order must have one cart.
- Carts/Products
  - Each cart may include one, or many products.
  - Each product may be included in one, or many carts.

Below is the ERD at this point, in its First Normal form.

![ERD_1NF](https://user-images.githubusercontent.com/37968023/197009151-b1511fef-f4b2-4b6e-9e0b-4d684952d647.png)

## ERD Expansion
Now that the ERD has a basic structure outlined, it must be expanded to account for the many-to-many relationships between Carts/Products and Users/Addresses. It is assumed that each regular entity has their own unique ID, so the intersection entities created will borrow these identifiers to form their own composite Primary Key.

![ERD_2NF](https://user-images.githubusercontent.com/37968023/197508973-fb2efdb9-959c-44e8-baf1-e99e3493a5c7.png)

From this point, the attributes can be added to the ERD (I left them off up to this point to avoid clutter).

![ERD_3NF](https://user-images.githubusercontent.com/37968023/197566525-ec3ed8de-4a84-4a36-ab7d-7e8b1163c806.png)

The ERD tool that I used to create these diagrams is slightly limited, in that I don't have the option to include notes or data types, however it is useful in its simplicity and ability to clearly show the iterative nature of designing the database. 