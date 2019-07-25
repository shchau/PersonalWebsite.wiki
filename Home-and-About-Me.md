# A Reusable Planet

The Home page and the About Me page both use an animated rotating planet with text displayed on it, with the text changing upon the planet being clicked.
 
The planet takes in a string as a prop that contains the path to the image to be used for the planet "texture" and an array containing the desired text. 

![Spacey: The Home Page with a planet that says "Welcome"](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/HomePage.png)

The planet "rotates" by moving horizontally along a still image using keyframes. 
The initial entering animation of the planets, and their bounce when clicked is done using a library called Posed.  

Clicking the planet will iterate through the array of desired strings to display, looping back to the start once the end is reached. 

![Spacey: The Home Page with a planet that says "Use the Sidebar to Navigate"](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/HomePageTextChange.png)


