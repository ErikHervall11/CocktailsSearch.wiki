Here's the updated feature list to include the Full CRUD for ingredients as the fourth feature and AWS as a bonus feature:

# Cocktail Search Feature List

## My project, Cocktail Collective, is a platform where users can create, share, and discover cocktail recipes. Users can save their favorite cocktails and manage their personal ingredient inventory to see what cocktails they can make.

### Cocktail Search has one type of user account. Users can create profiles to save their favorite cocktails, manage ingredients, and share their recipes with the community.

# User Full CRUD:

## New user creation, log in, log out, and guest/demo login

* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (posting cocktails, adding favorites).
* Logged in users are directed to the home page.
* Logged out users are directed to the landing page.
* Signup info for users: email, username, password, first name, last name, and profile image URL.

# 1. Cocktail Full CRUD:

## Create Cocktails

* Logged in users can post new cocktails.
* Users can submit a new cocktail, including its name, description, instructions, image URL, ingredients, amount, and unit.
* Created cocktails are listed on the user's profile page.

## Viewing Cocktails

* Logged in or logged-out users can view a selection of the most recently posted cocktails.
* Users can view the ten most recently posted cocktails on the /cocktails page.
* Users can view the content of a specific cocktail, including its name, description, instructions, image, and ingredients/recipe on the /cocktails/:id page.

## Updating Cocktails

* Logged in users can edit their cocktails.
* Users can click "Edit" to make permanent changes to cocktails they have posted.
* Editing can be done on the /cocktails, /cocktails/:id, or /users/:id/cocktails pages.

## Deleting Cocktails

* Logged in users can delete their cocktails.
* Users can click "Delete" to permanently delete a cocktail they have posted.
* Deleting can be done on the /cocktails, /cocktails/:id, or /users/:id/cocktails pages.

# 2. Full Comment CRUD:

## Comments

* Logged in users can post new comments on cocktails.
* Users can click on the "comment" button on the /cocktails/:id page to write and submit a new comment.
* Users can view the posted comments on the /cocktails/:id page.
* Logged in users can edit their comments by clicking an Edit button associated with the comment on the /cocktails/:id page.
* Logged in users can delete their comments by clicking a Delete button associated with the comment on the /cocktails/:id page.

# 3. Favorites Partial CRD:

## Favorite Cocktails

* Logged in users can add cocktails to their list of favorites.
* Logged in users can remove cocktails from their list of favorites.
* Users can view their favorite cocktails on their profile page.

# 4. Ingredient Full CRUD:

## Create Ingredients

* Logged in users can add new ingredients to the platform.
* Users can submit a new ingredient, including its name.
* Created ingredients are listed on the user's profile page.

## Viewing Ingredients

* Logged in or logged-out users can view a selection of ingredients.
* Users can view the content of a specific ingredient on the /ingredients/:id page.

## Updating Ingredients

* Logged in users can edit ingredients.
* Users can click "Edit" to make permanent changes to ingredients they have posted.
* Editing can be done on the /ingredients, /ingredients/:id, or /users/:id/ingredients pages.

## Deleting Ingredients

* Logged in users can delete their ingredients.
* Users can click "Delete" to permanently delete an ingredient they have posted.
* Deleting can be done on the /ingredients, /ingredients/:id, or /users/:id/ingredients pages.

# 5. Search Partial CRUD:

## Search Cocktails

* Logged in users can search a cocktail api by name or ingredient.
* Users can view the search page results based on input.

## Bonus Features

* **Store Ingredients on User Profile**
  - Logged in users can add ingredients to their personal inventory on their profile page.
  - The platform shows users what cocktails they can make based on the ingredients they have in their inventory.

* **AWS Integration**
  - Use AWS S3 to store and serve images for user profiles and cocktail images.