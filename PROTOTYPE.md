## API Description:
Right now the API supports creating a trip, updating a trip, deleting a trip, and inviting users to a trip.
Additionally, it supports getting all trips for a particular user.

For authentication and user management we are using Auth0 and so the actual management of the user object is done via Auth0. 

## Search

### Criteria
Current search allows you to search for campgrounds by two fields. 
- Search Term
- National Park Name

Upon executing this search a request is sent out to nps.gov/api and the results are retrieved.

Afterwhich a user can additionally search through the results.

We couldn't find an API that would allow us to query more specific components of a campsite:
This is the API we are using: https://www.nps.gov/subjects/developer/api-documentation.htm#/campgrounds

### Results

After searching the output is a grid of cards that contain some basic information about a campground
- Campground Name
- Campground Description
- Topography of Location (Using Mapbox)

Example Query: In typing Bridalveil in the Campground Name and YOSE as the Park Code, a user should see:
Bridalveil Campground as the one card.

### Details
Upon clicking the campground card, a user is navigated to another page that gives them more information about the
campground over a backdrop of the campground's location on a map (MapBox).

The details are:
- Campground Name
- Description 
- Number of campsites
- Obviously the location (given by the map)
- Availability
- etc

### Prototype Deployment:

Client: https://camps-react-client.herokuapp.com/
Server: https://camps-node-server.herokuapp.com/