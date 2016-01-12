Authentication and Security
- Users register by providing their name, e-mail, and password
- The e-mail and password are used to sign in
- Passwords are held in the database, and encrypted in case of a security flaw
- XSRF and XSS issues are prevented by calling Web2Py database functions
- SQL Injection is prevented by creating enunmated fields and calling Web2Py database functions
		
Item List
- There are three types of item lists, each with a different level of visibility is specified when you create an item
- Public, can be seen by all users of 
- Friend, can be seen by all users on your friend list
- Private, can only be seen by you

Viewing items:
- Each of the item lists displays the items corresponding to its level of visibility
- The items can be searched using the search bar above the items
- Items can be filtered according to the different fields (ascending or descending) by clicking on each of the field labels
- Lists of items can be exported to a number of different downloadable files including CSV, HTML, JSON, TSV, XML

Google maps API:
- Users can view the location of each item in a map embedded into the view item screen
- A search for the string defined in the location field is used to request a generated map from Google, and is embed into an iframe
- Uses an API key requested from google for use with a team-shared Google account

Edit / Delete Items:
- You can edit each of the item's fields if a mistake was made or to update the item's status
- You can also delete an item completely if needed
- StuffShare items also features integration with Google Maps API
- The items in the location field are parsed and searched on an included 

Friends
- Users can add other users on StuffShare as friends
- Users click “Add Friend” and search for the friend they wish to add
- Users can then view the profiles of the user, and decide whether to add them or not
- Adding the user will send a friend request, once the user accepts from the “Friend requests” screen, both users will be able to see each others’ items that have visibility marked as “friend.”
- The friends can be viewed from the friends list page
- Searching is done using keywords, results for both users and friends on the friend list can be sorted by their fields by clicking on the labels (ascending or descending)

Querying Amazon and IMDB
- On the lookup page, users can enter an ISBN-10 or ISBN-13, and the program will query Amazon to return the title, edition, author, publisher, publication date, and image links corresponding to that ISBN (if it is a valid ISBN that Amazon knows about).
- On the lookup page, users can enter a movie title, and the program will query IMDB or omdbapi.com to find the corresponding movie -- the IMDB ID can then be used as a key to generate an IMDB link.
