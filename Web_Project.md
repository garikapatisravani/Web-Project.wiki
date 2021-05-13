**# Diet Recommendation System**

**Registration Page**

For the registration page, the Username, First Name, Last Name, Password and Confirm Password are required fields.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/Register.png)

**Registration Screen Validation**

Validated all the fields using reactive forms. 

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/Validations.png)

**Login Page**

In Login page, the Username and Password are the required fields.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/Login.png)

**Dashboard Screen**

Once the user is logged in, he/she will be able to view the dashboard which displays different kinds of diets available for weight loss.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/typesOfDiets.png)

**Know Your BMI Screen**

User can calculate their BMI value by giving the height(inches/cm) and weight(kgs/lbs.).

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/BMI.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/BMI%20Results.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/BMI%20Results%201.png)

**Find Recipes**

User can search the recipes by giving the nutrients, ingredients, and cuisine.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/findRecipes.png)

**Recipe by Nutrients**

Recipes will be displayed according to the quantities of the nutrients entered like fat, protein, calories, etc.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/byNutrients.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/byNutrients1.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/recipeResults.png)

**Recipe by Ingredients**

Recipe search based on the ingredients used in the preparation of the recipe. For example, if the user enters fish, milk, egg then recipes with those ingredients will be displayed.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/byIngredients.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/byIngredients1.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/recipeResults1.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/recipeResults2.png)

**Recipe by Cuisine**

Recipes will be displayed based on the specifications(like chicken with less oil) and cuisine(Italian, Indian) provided by the user.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/byCusine.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/byCusineResults.png)

**Check Nutrition By Dish Name**

User can find the amount of nutrients like carbs, protein, fat, etc. present in the dish entered.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/checkbyName.png)

**Nearby Restaurants with Desired Food**

User can find the nearby restaurants by giving the recipe name that he would like to have in a particular place.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/restaurants.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/restaurantsResults.png)

**My Favorites**

User can add recipes to his favorites list so that he can access that without searching for it.

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/favourites.png)

**Detailed Recipe with Instructions**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/recipeInstructions.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/recipeInstructions1.png)

**Important Code Snippets**

Below are some of the important code snippets from the project

**Authentication using Passport.js**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/passportjs.png)

**Login Route in Express.js**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/loginRoute.png)

**Register Route**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/registerRoute.png)

**Adding Recipes to Favorites**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/addFavRoute.png)

**Favorites Model**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/favoriteModel.png)

**User Register Model**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/registerModel.png)

**MongoDB Connection Driver & Allowing Headers**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/DBConnection.png)

**BMI Calculator**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/BMICode.png)

**Angular Routes**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/angularRoutes.png)

**Service File**

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/angularService1.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/angularService2.png)

![](https://github.com/garikapatisravani/Web-Project/blob/main/screenshots/angularService3.png)

**Work sharing/Module sharing between teammates.**

* Sarath Krishna Manikonda : Find Recipes, Know your BMI, Authentication, Reusable Recipe with Instruction Modal, Documentation
* Sravani Garikapati: Type of Diets, Check Nutrition by Name, Nearby Restaurants, Adding to Favorite Backend Route, Documentation
* Vamshi Jakkula: Login Screen, Registration Screen, Calorie Budget, , New Tab in frontend for Favorites, Documentation

**Any issues, blockages with the project**

* Did not find the API to calculate the BMI value of a person. So, we have managed to calculate based on the formula.
* For the Edamam Nutrition Analysis API, got the cors error.
* Faced CORS error issue for the PUT operation that was implemented in Express.js and that got fixed by adding the below header in the server side code.
* res.header("Access-Control-Allow-Methods","*");
* Faced issue with the CRUD operations using Mongoose like FindOneandUpdate(), Reference Object with the user id.
* Tried to implement the BMI api in Express.js with the help of Tensor flow but faced difficulty in training the Model.




