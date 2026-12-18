# Food Delivery App

**More Clarity at :** https://siddhubn.github.io/FoodDeliveryApp/

A Java console demo of the path from menu setup to order placement and delivery assignment. Admins manage restaurants, menus, and delivery people. Customers browse menus, build a cart, and place orders.

## Run locally

Install JDK 17. From the repository root on a POSIX shell:

```sh
mkdir -p out
find src -name '*.java' > out/sources.txt
javac -d out @out/sources.txt
java -cp out com.tns.fooddeliverysystem.application.FoodDeliverySystem
```

Start by adding a restaurant and menu item in the admin menu. Create a customer and place an order in the customer menu, then return to the admin menu to assign a delivery person.

The `application` package handles terminal input, `entities` models menus and orders, and `services` manages the in-memory records. There is no database or payment integration; data resets when the program exits.
