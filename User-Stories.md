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
    * I can log out of my account and be redirected to a page displaying the landing page with pins.
      * So that I can easily log out to keep my information secure.

## Pins

### Create Pins

* As a logged in user, I want to be able to post new pins.
  * When I'm on the `/new` page:
    * I can create and submit a new Pin by giving it an image, title, description, and tags.
      * So that I can share my pictures, memes, interests, and aesthetics with people.

### Viewing Pins

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Pins.
  * When I'm on the `/` page:
    * I can view recently posted Pins.
      * So that I can read and interact with the thoughts and comments from people.

* As a logged in _or_ logged out user, I want to be able to view a specific Pin and its associated comments and amount of likes (favorites or reacts).
  * When I'm on the `/pins/:pinId` page:
    * I can view the content of the Pin, as well as the associated comments and likes.
      * So that I can read and interact with the thoughts and comments from people, and add my own thoughts in the comments.

### Updating Pins

* As a logged in user, I want to be able to edit my Pins by clicking an Edit button associated with the Pin anywhere that Pin appears.
  * When I'm on the `/pins`, `/pins/:pinId`, or `/users/:id/pins` pages:
    * I can click "Edit" to make permanent changes to Pins I have posted.
      * So that I can fix any errors I make in my Pins.

### Deleting Pins

* As a logged in user, I want to be able to delete my Pins by clicking a Delete button associated with the Pin anywhere that Pin appears.
  * When I'm on the `/pins`, `/pins/:pinId`, or `/users/:id/pins` pages:
    * I can click "Delete" to permanently delete a Pin I have posted.
      * So that when I realize I shouldn't have publicly posted a Pin, I can easily remove it.


## Comments
### Creating Comments
* As a logged in user, I want to be able to leave a comment on any Pin.
  * When I'm on the /pins/:pinId page:
    * I can write and submit a comment on the Pin.
      * So that I can share my thoughts, feedback, or ask questions about the Pin.

### Viewing Comments
* As a logged in or logged out user, I want to be able to view comments on a specific Pin.
  * When I'm on the /pins/:pinId page:
   * I can see all comments associated with the Pin, including the username of the commenter and the date the comment was posted.
    * So that I can read and engage with other users' thoughts on the Pin.

### Updating Comments
* As a logged in user, I want to be able to edit my own comments.
  * To edit a specific comment when I'm on the /pins/:pinId page:
    * I can click "Edit" next to my comment to make changes.
      * So that I can correct any mistakes or update my comment if I have additional thoughts.

### Deleting Comments
* As a logged in user, I want to be able to delete my own comments.
  * When I'm on the /pins/:pinId page:
    * I can click "Delete" next to my comment to remove it permanently.
      * So that I can remove any comments I no longer wish to display on the platform.
