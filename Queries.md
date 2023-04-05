There are SIX (6) Queries Implemented in this Website

(1)There are two queries on the front-page. 
      -One queries the custom post type called 'past-events' , it retrieves two instances of the past-events object and displays it onto the front-page
      -Another query on the homepage is querying two generic posts with the post ID's of 137 and 108 respectively, it then displays these posts (reviews) 
        on the front page as a preview ery is used to only retrieve and display the staff members whose post ID's are in rlation to the 
    "past-event" (i.e. It will only display staff members specfici to each past-event)
    -The other query, querires the venues associated with each specific past-event from its relevant ID, so it will retrieve the venue object related to 
    the past-event and display it
    -There is also a query which retrieves all of the reviews related to that given event and lists it out (scroll to the bottom of the single-past- 
     events.php page

(3) Lastly there is a query on the single.php (single review). This query retrieves all past-event objects which are related (via custome fields) to that specific single review based on their IDs, it then displays the past-event along with its related reviewto the generic post listing

(2) On the "single-past-event.php" file there are three queries
    -A custom field "Staff Member" is retrieved and a query is used to only retrieve and display the staff members whose post ID's are in rlation to the 
    "past-event" (i.e. It will only display staff members specfici to each past-event)
    -The other query, querires the venues associated with each specific past-event from its relevant ID, so it will retrieve the venue object related to 
    the past-event and display it
    -There is also a query which retrieves all of the reviews related to that given event and lists it out (scroll to the bottom of the single-past- 
     events.php page

(3) Lastly there is a query on the single.php (single review). This query retrieves all past-event objects which are related (via custome fields) to that specific single review based on their IDs, it then displays the past-event along with its related review