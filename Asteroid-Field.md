# An Interactive Learning Experience 

The Asteroids page displays a random number of asteroids appearing in set spawn locations with the instructions "Click the Asteroids" on screen when the page loads. 
The instructions will go away over time or when clicked.  

![Spacey: The Asteroids field page](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/AsteroidsPage.png)

Clicking the asteroids will cause them to "explode" by changing the background-image they use, and then setting a timeout to use a callback to the parent component to unmount the individual asteroid. 

![Spacey: The Asteroids field page with an asteroid exploding](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/AsteroidExploded.png)

When all the asteroids are gone, a modal will appear displaying a random Wikipedia article retrieved through their API, using it's title, description, and image (if applicable, else we display a "No image available" picture. 

![Spacey: The Asteroids field page](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/AsteroidRewardModal.png)

Closing the modal will cause a new set of asteroids to appear with a new randomly selected Wikipedia article. 