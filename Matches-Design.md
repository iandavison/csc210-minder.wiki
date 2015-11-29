# Matches Design
## Specifications
* Creation of a concert request
* Ability to respond to requests in your given area
* Ability to see requests you've responded
* Ability to see requests you have made and who has responded

### Request Content
Concert, Location, Creator, Number of People to Attend, Who is attending, Concert Date and Time

## Backing Store
* Request Database: Concert, Location, Creator, # of people to attend, concert date and time, request ID
* Attending Database: request ID, attendee

## API Calls
* Get attendees Request ID -> list of attendees
* Get your requests -> userID -> list of requests
* Get your attendance -> userID -> list of requets
* Get requests Locations -> Active requests (we have to figure out what will determine location attribute)
* Create requests (this is pretty simple)
* Delete requests (need to delete attendees for that request)
* Update requests (should probably only be able to update attendees, maybe only increase number)
* Attend (create attendee) concert ID, attendee user ID -> create in DB
* Unattend (delete attendee) concert ID, attendee user ID -> delete in DB

##Challenges
* Getting song kick information ready to be turned into a request
* Location based matching I'm not sure who we should do that