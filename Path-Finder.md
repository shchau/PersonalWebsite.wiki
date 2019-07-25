# A Visualization

The Path Finder page is a path finding visualization that uses the A* search algorithm. 
The grid itself is made by using CSS grid and I've made it so that the size can be easily changed in the Path Finder page file itself.
Each cell is a component that's connected to a Redux store that contains the actual state of the grid during and after the path finding. Depending on the state of each cell (node), the color changes. 

The Green cell is our starting point. 
White means the cell hasn't been explored yet.
Blue-Grey cells are obstacles that cannot be traveled through for the path finder, together they form walls.
Light Blue means the cell has been explored. 
Dark Blue means this cell is part of the optimal path we found. 
Finally, the Red cell is our goal.

![Spacey: The Path Finder page](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/PathFinder.png) 

If a path to the goal exists, meaning the Light Blue cells can and do reach the Red cell, then the optimal path found by the algorithm will be displayed by turning the Light Blue cells on that path to be Dark Blue.

![Spacey: The Path Finder page with a successfully found path](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/PathFound.png) 

You can click on white cells to turn them into obstacles (and vice versa). This will allow for different grid layouts aside from the randomly generated starting grid and to create scenarios where no possible path exists. 

![Spacey: The Path Finder page with no possible path found](https://raw.githubusercontent.com/shchau/PersonalWebsite/master/screenshots/PathFailed.png) 

