## Website User Roles:
Event Manager:
* Username: Event-Manager1
* Password: Bestevent@Manager

-> This user role was created to manage the Past-Events custom post type. User(s) of this role would have the privilege of editing and deleting any past events posted to the website. The user would also be able to add past event post to the website.

Staff Manager:
* Username: HR-Joe
* Password: Beststaff@Manager1

->Users with this role would have the ability to add new staff members to the staff_members post type exclusively. They can also update and remove existing staff members from the post type.

Venue Officer:
* Username: Bob Builder
* Password: 12345

-> This user role would allow the individual to add new venues to the Venues custom-post-type on the website which is directly correlated to past-events on the website. The user can also add and remove existing venues to the website.

Subscriber:
* Username- Timothy
* Password- Timothy

-> This is a generic User role type from WordPress. Any user who completes the open registration to the website. This user would not have the ability to view the WordPress dashboard of the website but only the front end pages. The subscriber can only add posts to the blog styled reviews section.

WordPress Admin:
* UserName: Simmywill
* Password: Sim@151995

->The above is is the credentials for our sites Admin. This user role will have full access to the entire WordPress dashboard and can make changes with any custom post types and pages as they see fit. This user would also have the ability to add and remove users. 
## Queries:

There are SIX (6) Queries Implemented in this Website

1. There are two queries on the front-page. 
      -One queries the custom post type called 'past-events' , it retrieves two instances of the past-events object and displays it onto the front-page
      -Another query on the homepage is querying two generic posts with the post ID's of 137 and 108 respectively, it then displays these posts (reviews) 
        on the front page as a preview ery is used to only retrieve and display the staff members whose post ID's are in rlation to the 
    "past-event" (i.e. It will only display staff members specfici to each past-event)
    -The other query, querires the venues associated with each specific past-event from its relevant ID, so it will retrieve the venue object related to 
    the past-event and display it
    -There is also a query which retrieves all of the reviews related to that given event and lists it out (scroll to the bottom of the single-past- 
     events.php page

     Lastly there is a query on the single.php (single review). This query retrieves all past-event objects which are related (via custome fields) to 
     that specific single review based on their IDs, it then displays the past-event along with its related reviewto the generic post listing

2. On the "single-past-event.php" file there are three queries
    -A custom field "Staff Member" is retrieved and a query is used to only retrieve and display the staff members whose post ID's are in relation to the 
    "past-event" (i.e. It will only display staff members specific to each past-event)
    -The other query, querires the venues associated with each specific past-event from its relevant ID, so it will retrieve the venue object related to 
    the past-event and display it
    -There is also a query which retrieves all of the reviews related to that given event and lists it out (scroll to the bottom of the single-past- 
     events.php page

3. Lastly there is a query on the single.php (single review). This query retrieves all past-event objects which are related (via custome fields) to that specific single review based on their IDs, it then displays the past-event along with its related review

