Welcome to the Book-app project wiki!

## Home
When the app starts up we are on the home page where it explains how to create, edit, delete and read the reviews.
At the top of the home page there is a navigation bar so you can navigate to create or read reviews.

## Create Review
On this page there is a form prompting the user to enter the title of the book, a rating out of 5, a review and a cover URL.
There is a button to submit the review labelled "Create Review". When the button is clicked it does not redirect anywhere, only saves the review to the server. I though it was better not to redirect here as it would save time if multiple reviews were to be made at the same time.

## Reviews
On this page you will see the reviews displayed as cards. Under each review there is a delete button as well as an edit button. On clicking delete, the review is deleted from the server and the reviews page is reloaded to show the remaining reviews. On clicking edit you are redirected to the edit reviews page.

## Edit Review
On this page you are shown a form similar to that of Create Review except all the inputs are already filled in with the current data. Here you can edit the data and when finished click the "Change Review" button. Clicking this button updates the server redirects to the reviews page where you will see the review has been updated.