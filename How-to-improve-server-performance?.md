# Why are codes separated such as model, controllers, and routers? 
We can test the code easily by using test modules. As we implemented the code that way, we only can manage the feature for each with reduced dependency.

# Why dose server have various types of databases which are Maria DB, Mongo DB, and Redis DB?

- Maria DB stores user information which has user's id, user's name, user's profile picture and so on.

- Mongo DB stores plogging activities which have plogging picture, distance, calories and so on.

- Redis DB stores ranking information which has monthly and weekly ranking. 

# How to take care of API issue? 
By using the swagger and swagger middle ware, we can manage the API test. If API have empty parameter or the wrong type of parameter, swagger automatically checks out the error. Therefore the error management code is reduced. And we don't need to fix the issue that much that way.

# Why do we use ORM?
The most important reason to use an ORM is so that you can have a rich, object oriented business model and still be able to store it and write effective queries quickly against a relational database.