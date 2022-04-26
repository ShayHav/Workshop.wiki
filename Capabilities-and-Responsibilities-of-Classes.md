•   **MarketSystem**– represents the whole system. 
    This class interacts with 'Users' package - creates the system manager, users are visitors in the market. 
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

•   **ShopPolicy** – manages all the policy related to the shop – discounts for products, purchase policy for products and products prices. 

•   **Inventory** – manages all the inventory of the system. With every purchase completed, has the responsibility for updating the product's available 
    units in the inventory. Also, the class must not allow completing order of product with X units (for example) when there are less then X units of 
    the product in the inventory. 

•   **Product** – represent a general product, each shop can choose whether to sell it or not. 
