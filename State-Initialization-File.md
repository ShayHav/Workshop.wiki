# State Initialization File
In order to initialize the system with a given state a file name state_init.json need to be placed in resources folder.
## file's properties
a JSON with the following formula:
{"functions": [{"function": <function_name>, "args": [arg1, arg2, ... , argk]}

## supported functions:

### Start Market
* **function name:** "StartMarket"
* **arguments:** none

### Enter Market
* **function name:** "EnterMarket"
* **arguments:** none

### Register User
* **function name:** "Register"
* **arguments:**
    1. "-GuestI" where I is the number of the guest who enter the market and we want him to become a registered.    
    2. username -  _a string, the username to the registered user_.
    3. password -  _a string, the password to the registered user_.

### Login
* **function name:** "Login"
* **arguments:**
    1. "-GuestI" where I is the number of the guest who enter the market and we want him to become a registered.    
    2. username -  _a string, the username to the registered user_.
    3. password -  _a string, the password to the registered user_.

### Logout
* **function name:** "Logout"
* **arguments:**    
    1. username -  _a string, the username who logout_.

### Create Shop
* **function name:** "CreateShop"
* **arguments:**
    1. description - _a short string that describe to shop we want to open_.    
    2. username -  _a string, the username to the logged in user who open the shop_.
    3. shop name -  _a string, the name of the shop to be opened_.

### Add Product To Inventory
* **function name:** "AddProductToShopInventory"
* **arguments:**
    1. serial number - _an integer, the serial number of the product to be added to the store's inventory._
    2. product name -  _a string, the name of the product_.
    3. description -  _a short string that describe the product._
    4. category - _a string of the category that item is belong to._
    5. price - _a double, the price of the product_.
    6. username - _a string, the username of the user who want to add the product to the store's inventory_.
    7. shopID- _an integer, the shop id is the number the shop in a sequential opened order_.  

### Appoint Shop Owner
* **function name:** "AppointNewShopOwner"
* **arguments:**
    1. shopID- _an integer, the shop id is the number the shop in a sequential opened order_. 
    2. appointee -  _a string, the username of the user that will be appointed to be a store owner_.
    3. appointer -  _a string, the username of the owner or founder, who appoint the apointee to be a shop owner._

### Appoint Shop Manager
* **function name:** "AppointNewShopManager"
* **arguments:**
    1. shopID- _an integer, the shop id is the number the shop in a sequential opened order._ 
    2. appointee -  _a string, the username of the user that will be appointed to be a store manager._
    3. appointer -  _a string, the username of the owner or founder, who appoint the apointee to be a shop manager._

### Appoint System Manager
* **function name:** "CreateSystemManager"
* **arguments:**
    1. appointer -  _a string, the username of a current system manager that create the new system manager._ 
    2. appointee -  _a string, the username of the user that will be crated as a system manager._
    3. password -  _a string, the password of the appointee._
