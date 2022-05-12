1.  A user will have A single identifiable name in system.
    Enforcing class – UserController.

2.  System must always have a minimum of one SystemManager.
    Enforcing class – MarketSystem.

3.  SystemManager must be a subscribed user.
    Enforcing class – UserController.

4.  ShopOwner and ShopManager must be a subscribed user.
    Enforcing class – Shop.

5.  Only market users can perform actions in market – userController

6.  An active shop must have at least one ShopOwner.
    Enforcing class – Shop.

7.  A store must have purchase types and discount types. There can be defaults for these types.
    Enforcing class – Shop constructor, Discount policy, Purchase policy.

8.  A store must have purchase policy and discount policy. There can be defaults for these policies.
    Enforcing class – Shop constructor, Discount policy, Purchase policy.

9.  A User has a single cart which is composed from all their ShoppingBaskets.
    Enforcing class – Cart.

10.  A User may a have a max of one ShopppingBasket in each shop.
     Enforcing class – Cart.

11.  A User’s cart is in their Sole possession. No Users can Alter another User’s cart.
     Enforcing class – User.

12.  Inventory of a product in shop may not be negative.
     Enforcing class – Inventory.

13.  The Number of products purchasable in a shop does not exceed the Inventory of the product in shop.
     Enforcing class – Shop.

14.  Users can be only debited for purchases that were completed by them.
     Enforcing class – Shop.

15.  Users can be only debited for the amount due of the purchase.
     Enforcing class – Shop.

16.  A checkout process is successful only if payment went through and only if supply was confirmed.
     Enforcing class – Shop.

17.  A Seller may receive payment only for Successful purchases.
     Enforcing class – MethodsOfPayment (External Service).

18.  System must always be connected to a PaymentService at all times.
     Enforcing class – ExternalConnector.

19.  System must always be connected to a SupplierService at all times.
     Enforcing class – ExternalConnector.





•	Responsibility for external services requests: ExternalConnector is responsible for making the connections, disconnecting, sending requests to services.

•	Responsibility for Consistency: In each class we have a set of methods which are responsible to enforce the relevant constraint. The Market is consistent because we ensure that each component of the system is consistent.
•	Responsibility for user privacy: UserController and User Classes are responsible for obscuring unique identity data.

