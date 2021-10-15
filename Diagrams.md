# Documenting Architecture Views

# Logical View

## State Diagram
![State Diagram](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/state_diagram_new.drawio.png)

### In the state diagram we see that we first see the login page where we can navigate to registration page if you have not registered and if you have registered you can login. After a successful login you can go to the home page where you can see the items. You can either add the items to cart or to favorites.  

## Class Diagram
![Class Diagram](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/class_diagram_new.drawio.png)

### The following classes can be found in the app. A product class which has a name, price, picture and a description which are all saved as strings. A user which is has a name, surname, email, date of birth, and password. The registration class has all the user properties while login has only email and password from user. Modal class, cart class and favorite class all have product class. 



# Development View

## Component Diagram
![Component Diagram](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/ComponentDiagram_new.drawio.png)

### The components shows that you open the app and browse the items, the items are from the product database component and are brought to the front through queries and requests. Adding items to cart and favorites also sends the items to the database component.



# Process View

## Activity Diagram
![Activity Diagram](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/ActivityDiagram_new.drawio.png)

### Activity diagram show that if you are a new member you are taken to the registration page where you enter all the required details, they are then verified and you are taken to the home page. If verification fails you go back to registration page. Else you can login if you already have an account. From the landing page you can view particular items, add them to cart, view more details on the item and/or add it to favorites. You can also search for a specific item if found it will show if not it takes you back to home page. You can also logout from the home page.

## Sequence Diagram
![Sequence Diagram](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/SequenceDiagram.drawio.png)

### A user can be able to login or register, depending on whether they are a verified user already or not. Necessary validations are done to identify the user. After a user has been verified, is then redirected to the Homepage where they will be able to see items that are on sale. A user can be able to add items to cart and also to favorite, when they are satisfied they can then proceed to completing a purchase, where they will be required to enter their preferred address.  



# Physical View

## Deployment Diagram
![Deployment Diagram](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/deploymenty_Diagram_new.drawio.png)

### The interface queries data from the server, where the sever is connected to apache and my_sql database. The server fetches the data from the databases and returns it back to the interface then display it.



## Use Case Diagram
![Use Case](https://github.com/NihalSeegobin/WitsMarketplace/blob/Diagrams/Diagram_Pictures/usecase_diagram_new.drawio.png)

### A user can do the following: they can register a page in the app, they can login once registered, view items, view more items of a specific category, add items to cart, search items and add items to favorites.
