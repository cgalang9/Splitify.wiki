# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Expenses

### Create an expense
* As a logged in user I would like to be able to add an expense to a group I am a member of.
  * When I am on any page expect the landing page
    * I can click the "Add an expense" button, I can add an expense for a group and choose which members of the group will share the expense.

### Update an expense
* As a logged in user I would like to be able to update an expense to a group I am a member of.
  * When I am on the group page `/group/:groupId`
    * For any expense in the group, I can update the expense and its details.

### Delete expenses
* As a logged in user I would like to be able to delete an expense in a group.
  * When I am on the group page `/group/:groupId` or the all expenses page `/all`
     * I can click an X button beside the expense to permanently delete it

### View expenses
* As a logged in user I would like to be able to browse all my expenses.
  * When I am on the group page `/group/:groupId`
    * All expenses of the group is listed.
    * When I click the expense, the expense expands and displays the details of that expense.
  * When I am on the all expenses page `/all`
    * All expenses of the user is listed.
    * When I click the expense, the expense expands and displays the details of that expense.


## Payments

### Make a payment
* As a logged in user I would like to be able to pay another user in a group I am a member of.
  * When I am on any page expect the landing page
    * I can click the "Settle Up" button to pay a member of any group I am a member of.

### Update a payment
* As a logged in user I would like to be able to update a payment made by me or made to me.
  * When I am on the group page `/group/:groupId` or the all expenses page `/all`
    * For any expense listed on the page, I can update the payment details.

### Delete a payment
* As a logged in user I would like to be able to delete a payment made by me or made to me.
  * When I am on the group page `/group/:groupId` or the all expenses page `/all`
     * I can click an X button beside the payment to permanently delete it

### View a payment
* As a logged in user I would like to be able to browse all payments made by me or made to me.
  * When I am on the group page `/group/:groupId` 
    * All payments made by me or made to me related to the group of the group is listed.
  * When I am on the all expenses page `/all`
    * All payments made by me or made to me is listed.



