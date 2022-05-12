•   **MarketSystem**– represents the whole system. 
    This class interacts with 'Users' package - creates the system manager, users are visitors in the market.
    Also, the class interacts with Shop package - mainly, shopController.
    Also, the class creates an external connection manager.  

•   **ExternalConnector**(singleton) – has a responsibility for creating and managing external connections, with authorized supply systems and payment 
    systems. 

•   **User**– main entity in our system.  Represent a visitor in the market, and a shopper in the market's shops. We have several kinds of user 
    states, that defines the capabilities and responsibilities available for him.

•   **Guest**– state of user. Has all the capabilities and responsibilities of guest-visitor as mentioned in the general requirement document. 

•   **Member**– state of user. Has all the capabilities and responsibilities of member-visitor as mentioned in the general requirement document.

•   **System-Manager**- subclass of member. Special kind of member-user, that has maximum permissions available in the system. 

•   **Shop** – main entity in our system. Has responsibilities for managing purchase and discount policy and enforcing them in user's purchases. 
    In addition, has responsibility in completing purchases process: receive approval for payment and supply of the items, save of the purchases, 
    updating the inventory about the items bought in the purchase. 

•   **PurchasePolicy** – manages purchase policy for products, what options of purchase we have per product.

•   **DiscountPolicy** – manages discount policy for products and in general for the shop. means, what kinds of discounts we can have in the shop.   

•   **Inventory** – manages all the inventory of the system. With every purchase completed, has the responsibility for updating the product's available 
    units in the inventory. Also, the class must not allow completing order of product with X units (for example) when there are less then X units of 
    the product in the inventory. 

•   **Product** – represent a general product, each shop can choose whether to sell it or not. 

•   **Cart** – represent a user's cart, which is assembled of many shopping-baskets. each shopping basket represent a shop, which a user has added a 
    product from this shop to the cart. The checkout process, the main process in our trade system, happens in cart. we can edit the cart freely 
    until checkout.

•   **Shopping Basket** – a collection of products from a certain shop, which the user chose to add to his main cart. we can edit the basket freely 
    until checkout.
