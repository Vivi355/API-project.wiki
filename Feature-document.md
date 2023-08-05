## User Authentication
1. Users can sign in, sign up and sign out

## Spot feature
1. Signed-in users can create a new spot 
2. A signed-in user can delete a spot from the user spot list
3. Signed in user can update a spot that belongs to that user
4. All users can view spots details

## Review feature
1. Signed-in users can create a review
2. Signed-in users can delete a review belonging to the user
3. all users can view the reviews of a spot

## API Routes
### Spots
POST   /api/spots/new            Create a new spot
GET    /api/spots/:spotId        View a spot's detail
PUT    /api/spots/:spotId/edit   updated details of a spot
DELETE /api/spots/current        Delete a specific spot

### Reviews
GET     /api/spots/:spotId        View a spot's reviews
POST    /api/spots/:spotId        Create a new review of a spot
DELETE  /api/spots/:spotId        Delete a review of a spot

