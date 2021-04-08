# Why are codes separated such as model, controllers, and routers? 
we can test the code easily by using test modules. As we implemented code that way, we only can manage the feature for each with reduced dependency.

# Why dose Server have various types of Database which are Maria DB, Mongo DB, and Redis DB?
- Maria DB stores user information which has user's id, user's name, user's profile picture and so on.

- Mongo DB stores plogging activities which have plogging picture, distance, calories and so on.

- Redis DB stores ranking information which has monthly and weekly ranking. 

# How to take care of API issue? 
By using the swagger and swagger middle ware, we can manage the API test. If API doesn't have parameter or wrong type of parameter, swagger automatically check out the error. So error management code is reduced. And we don't need to fix the issue that much that way.