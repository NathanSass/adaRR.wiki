Welcome to the adaRR wiki!

12/18/2015

**Current:** Have a first page laid out which shows what room type is selectable.


**Next Steps:** Connect react events to the room shape / next buttons that trigger/pass data to a http request function in the main react function which will converse with express and update state to trigger page2.


***

12/20/2015

**Current:** First page is laid out and buttons are connected to events. A basic router has been put into place on the frontend that will control how the layout gets rendered.

**Next Steps:** Refactor the views to yield to the specific content that pages need.

**Longerterm:** 
* Modularize the view code for each page
* build the UI for adjusting room size, and door location
* send the room size to backend and get back a list of possible initial room configurations.
* Output this to DOM
* Allow user to select one of these toilet configurations
* Display sinks, and other things and allow the user to place these items. Validate their placement.

***

12/25/2015

**Current:** Able to choose a room shape, adjust the room size and currently working to located the door.

**Next Steps:** Build the UI for inputting the door location. Then send to backend.

**Small Victories:**
*View code has been modularized and the router has been made more full featured to render specific pages and not reload the "layout portion"
* UI has been built for adjusting room size and it works/looks good.
* Built a good router that is flexible, deals with http calls nicely and updates the pages
* Updated to a es6 compiler and used some class based syntaxes.
* Have a stronger design pattern for the express/react relationship. Express accepts post requests and crunches numbers. React does the url manipulation to initialize and display the proper components when the successful http requests come back from express. 

**Longerterm:**
* send the room size to backend and get back a list of possible initial room configurations.
* Output this to DOM
* Allow user to select one of these toilet configurations
* Display sinks, and other things and allow the user to place these items. Validate their placement.

***

1/8/2016

**Current:** Able to locate the door and then display all the possible toilet configurations. Also, the app is up on Heroku

**Next Steps:** Design & develop the fixture validator.

**Small Victories:**
* (kind of large) Pushed app to Heroku. This turned out to be somewhat of a challenge.
* Built a mock-up for the fixture validator on Sketch.
* Updated UI to be more appealing.
* Removed a fair amount of bugs by mocking data if it is invalid, this should be updated with error or redirect messages to the user.

**Longerterm:**
* This feature is rather large and it will be the main functionality of the app. From here, it is just adding more fixtures and more complicated fixtures.
* Print the room with fixtures & add dimensions.
* The code for html5 canvas creation & manipulation is currently all different but does similar things. A refactor of this would be highly beneficial. 
***