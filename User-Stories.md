# Movies

### **Read**
* As a user, I can navigate to a page that displays all of the movies in the database 

Acceptance Criteria:

- [ ] There should be a navigation link to the "/movies" page
- [ ] The list of movies should be easy to read and tell apart from one another
- [ ] Each movie should include a link to that movie's single resource page (/movies/:id)

# Reviews

### **Create**
* As a logged in user, I can add a review for any movie  

Acceptance Criteria:

- [ ] At the bottom of a movie's page, there should be a form allowing me to add a review  
- [ ] The form should clearly indicate what information is necessary (text area to fill out, stars to select (out of 5) )
- [ ] If the form is submitted with invalid data, the form should re-render with error messages
- [ ] If the form is submitted correctly, the page will refresh and I should see my review

### **Read**
* As a logged in user, I can view all of the reviews I have written

Acceptance Criteria:

- [ ] When I click on "My Reviews" in the sidebar, I should be able view all the reviews I have written

### **Update**
* As a logged in user, I can edit my own reviews 

Acceptance Criteria:

- [ ] If I am viewing all my reviews (users/:userId/reviews), I should see an "Edit Review" button next to my review to take me to a form to edit a review 
- [ ] The form should clearly indicate what information is necessary (text area, stars (out of 5) )
- [ ] If the form is submitted with invalid data, the form should re-render with error messages
- [ ] If the form is submitted correctly, I should be redirected to that movie's page (where my edited review will be at the bottom of the page)

### **Delete**
* As a logged in user, I can delete my own reviews 

Acceptance Criteria:

- [ ] If I am viewing all my reviews (users/:userId/reviews), I should see a "Delete" button next to my review to delete my review
- [ ] Once the review has been deleted, the "Reviews" page will refresh and I should see that my review has been deleted 

# Collections

### **Create**
* As a logged in user, I can create a collection of movies 

Acceptance Criteria:

* On my "Collections" page:
> - [ ] I should see an "Add new collection" button that will allow me to create a new, empty collection 

* On a specific movie's page: 
> - [ ] There should be a button on the movie page asking me if I want to add the movie to a collection 
> - [ ] Once I click the button I should see a pop up asking if I want to add the movie to a new or existing collection 
> - [ ] Once I have successfully added the movie to a collection, I should stay on the movie's page and not be redirected and still see the "Add to Collection" button (since I should be able to add one movie to multiple collections)

### **Read**
* As a logged in user, I can view all of my collections

Acceptance Criteria:

- [ ] When I click on "Collections" in the sidebar, I should be able view all the collections I have created 

### **Update**
* As a logged in user, I can edit my own collections 

Acceptance Criteria:

- [ ] When I click on my "Collections", I should be able to edit any collection's name
- [ ] When I click on any single collection, I should be able to remove movies from the collection 

### **Delete**
* As a logged in user, I can delete my own collections 

Acceptance Criteria:

- [ ] When I click on my "Collections", I should be able to delete any collection

# Watch Status

### **Create**
* As a logged in user, I can add a watch status to a movie that is a part of one of my collections

Acceptance Criteria:

- [ ] When I want to add a movie to a collection, I will be required to select a watch status ("Watched", "Want to Watch", "Currently Watching") for that movie 

### **Read**
* As a logged in user, I can view the watch status of a particular movie in any one of my collections 

Acceptance Criteria:

- [ ] When I click on a specific collection, I should see all the movies in that collection categorized by watch status ("Currently Watching" movies at the top of the page, "Want to Watch" in the middle, and "Watched" at the bottom)

### **Update**
* As a logged in user, I can edit watch statuses of movies in my collections  

Acceptance Criteria:

- [ ] Under each movie in my collection, I should see an "Edit Watch Status" button
- [ ] Once I click on the "Edit Watch Status" button, I should see a dropdown with three options ("Watched", "Want to Watch", "Currently Watching") allowing me to edit the watch status 
- [ ] Once I have successfully edited the watch status, the page should refresh and render the update (the movie should be in the correct watch status category)
