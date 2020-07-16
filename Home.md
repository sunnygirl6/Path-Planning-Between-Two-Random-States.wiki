# [[Path planning between two random states]]
## Introduction
 '''Path planning''' is one of the most crucial issue in Robotics systems. It  has applications in such fields as autonomy, automation, video games, artificial intelligence, robotic surgery, architectural design [1]. The idea of path planning is to find a valid continuous path between start and goal states avoiding walls and obstacles. Many algorithms exist to solve this problem. For example, Dijkstra, A*, probabilistic roadmap, rapidly-exploring random tree with its extensions. The '''aim''' of this project is to create an application for reaching the goal state from the start one using three path planning algorithms - A*, rapidly-exploring random tree and rapidly-exploring random tree*. The distinguishing feature is that start and goal positions have to be placed randomly. For doing so, we use a programming platform MATLAB with some toolboxes for navigation and robotics purposes. As a result of the project a GUIDE MATLAB '''app''' has been created, which randomly generates start and goal positions and finds optimal paths between them using the above-mentioned algorithms.

## Work plan and methods

 The following steps were completed during the project:
1. ''Installation MATLAB toolboxes.'' We installed them for additional options that simplify the process of working with robots. The toolboxes are ROS Toolbox, Navigation Toolbox and Mobile Robot Simulation Toolbox.
2. ''Creation of a MATLAB Livescript (*.mlx)''. We created a livescript that creates or loads a virtual environment (occupancy grid) , implemented start and goal positions to be random, but in side the accessible space of the occupancy grid. Later this Livescript (*.mlx) was changed source code MATLAB file (*.m) as the project was moved to MATLAB GUIDE. For start and goal states randi() function was used [2], it generates pseudorandom integers. For upper limits of this function we used XWorldLimits and YWorldLimits of the map, meaning that the limitations are chosen in accordance with map, so in our programm different map can be used (the only things to change are loading file and the array name in it.) 
3. ''Implementation of Path Planning''. We implemented it using A*, RRT and RRT* using the following MATLAB Functions: plannerHybridAStar [3], plannerRRT [4] and plannerRRTStar [5]. For increasing the accuracy in RRT and RRT* algorithms, the number of iterations was changed to 50000. 
4. ''Moving software to MATLAB GUIDE''. GUIDE [6] stands for Graphical User Interface Development Environment. We created one window with "start" push button. After pressing, the callback function is called, a map is built from the loaded array with the usage of function binaryOccupancyMap(), the resolution is 1 cell per meter. Then consequently the path planners for A*, RRT and RRT* algorithms are running, start and goal positions are counted. In the end, the exact algorithms are executed with the help of function plan(planner, start_state, goal_state) and  the built paths are shown in the app's window. 
5. ''A friendly interface.'' We provided all the code with descriptive comments which briefly say what is done on the step. Status bar exists in the app with modes such as, "Press start", "Loading..." (shown after pressing "Start" button) and "Complete" indicating what's going on in the app.
6. ''Uploading Project Files on Github.''  Here you can find sourse files of the Project [7].

## Problems

 The largest problems we encountered with were:

# ''Creating a binary occupancy grid''. Several methods were used for creating a map. Additional tool with graphic interface (Simulation Map Generator) was installed and the binary map in it was created. The problem with it was that it was unchangeable (the structures fields were read-only), so we couldn't a little bit changed maps for creating the most interesting map. As solution we created a 20*25 array consisting of boolean values, where 1 means the cell is occupied and 0 for empty cells.
# ''Algorithm can't find a path.'' We increased the number of iterations in two algorithms (RRT and RRT*) and add small functions that check if the path has been found. Otherwise it sends "Path not found" message. 
# ''The''' set()''' function doesn't update the window'' to show the "Loading.." state. The solution was in adding "drawnow" function after it to automatically update the window.

## Presentation of the final work

 The interface before pressing a button "Start":

 <img src="https://sun6-13.userapi.com/f1SngDNjy0p_wjJtU_16q0rynOB0sLGNG3mYsg/zccZevkF0AY.jpg" alt="exa1"> 

 The interface while processing after pressing the button:

 <img src="https://sun6-19.userapi.com/OW0GgL9CH-kugmUz5AQ4axpluvQapEgz9unrVg/99B1QXKm53s.jpg" alt="ex1">
 <img src="https://sun6-16.userapi.com/8nXKLQvQoX0tJ8uV510zg4PEUFnHbSiD0pJaLA/64MRTJi5tlc.jpg" alt="ex2">

 Some examples after finishing building paths:
 
 <img src="https://sun6-19.userapi.com/RT_JqqVftau6EXWIYbmHuI13qhstsyAHhYNPFQ/O3laEbtgqLE.jpg" alt="example1">
 <img src="https://sun6-16.userapi.com/gwlQ8GdIBSqY2QhRfJ7h71NVYHnHXCpbCbhjPA/BmieMBuFw7c.jpg" alt="example2">
 <img src="https://sun6-19.userapi.com/dOM-Oelcw1sFRhWNHMJXFKFQJxqqOaD5jm_nEQ/FAhdMngw3ig.jpg" alt="example3">

## Conclusion

 During the work we created a MATLAB GUIDE app which generates two random states -start and goal- and find paths between them using A*, RRT and RRT* algorithms. App is provided with Status bar which indicates the state of the programm.

## Sources

1. https://en.wikipedia.org/wiki/Motion_planning. (Access date: 16.07.2020)
2. https://de.mathworks.com/help/matlab/ref/randi.html. (Access date: 16.07.2020) 
3. https://de.mathworks.com/help/nav/ref/plannerhybridastar.html. (Access date: 16.07.2020)
4. https://de.mathworks.com/help/nav/ref/plannerrrt.html. (Access date: 16.07.2020)
5. https://de.mathworks.com/help/nav/ref/plannerrrtstar.html. (Access date: 16.07.2020)
6. https://www.youtube.com/watch?v=Ta1uhGEJFBE. (Access date: 16.07.2020)
7. https://github.com/sunnygirl6/Path-Planning-between-two-random-states-MATLAB-