# Cocktail Search Feature List

## My project, Cocktail Collective, is a platform where users can create, share, and discover cocktail recipes. Users can save their favorite cocktails and manage their personal ingredient inventory to see what cocktails they can make.

### Cocktail Search has one type of user account. Users can create profiles to save their favorite cocktails, manage ingredients, and share their recipes with the community.

# User Full CRUD:

## 1. New user creation, log in, log out, and guest/demo login

* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (posting cocktails, adding favorites).
* Logged in users are directed to the home page.
* Logged out users are directed to the landing page.
* Signup info for users: email, username, password, and profile image URL.

# Favorites Partial CRUD:

## 2. Favorite Cocktails

* Logged in users can add cocktails to their list of favorites.
* Logged in users can remove cocktails from their list of favorites.
* Users can view their favorite cocktails on their profile page.

# Search Partial CRUD:

## 2. Search Cocktails

* Logged in users can search a cocktail api by name or ingredient.
* Users can view the search page results based on input.

# Cocktail Full CRUD:

## 3. Create Cocktails

* Logged in users can post new cocktails.
* Users can submit a new cocktail, including its name, description, instructions, image URL, ingredients, amount, and unit.
* Created cocktails are listed on the user's profile page.

## 4. Viewing Cocktails

* Logged in or logged-out users can view a selection of the most recently posted cocktails.
* Users can view the ten most recently posted cocktails on the /cocktails page.
* Users can view the content of a specific cocktail, including its name, description, instructions, image, and ingredients/recipe on the /cocktails/:id page.

## 5. Updating Cocktails

* Logged in users can edit their cocktails.
* Users can click "Edit" to make permanent changes to cocktails they have posted.
* Editing can be done on the /cocktails, /cocktails/:id, or /users/:id/cocktails pages.

## 6. Deleting Cocktails

* Logged in users can delete their cocktails.
* Users can click "Delete" to permanently delete a cocktail they have posted.
* Deleting can be done on the /cocktails, /cocktails/:id, or /users/:id/cocktails pages.

#Full Comment CRUD:

## 7. Comments

* Logged in users can post new comments on cocktails.
* Users can click on the "comment" button on the /cocktails/:id page to write and submit a new comment.
* Users can view the posted comments on the /cocktails/:id page.
* Logged in users can edit their comments by clicking an Edit button associated with the comment on the /cocktails/:id page.
* Logged in users can delete their comments by clicking a Delete button associated with the comment on the /cocktails/:id page.

## Bonus Features

* **Search for Cocktails by Name or Ingredient** (already have it working mostly)
  - Users can search for cocktails by entering a name or ingredient.
  - Search results display matching cocktails, allowing users to discover new recipes.

* **Store Ingredients on User Profile**
  - Logged in users can add ingredients to their personal inventory on their profile page.
  - The platform shows users what cocktails they can make based on the ingredients they have in their inventory.