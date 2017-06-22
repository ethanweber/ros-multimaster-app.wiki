Welcome to the ros-multimaster-app wiki!

We are using this wiki to document app functionalities, both those desired and those implemented.

4 major divisions of this project = { Client-side app, Connecting computers, Routing topics, Routing services}

***

### The client-side app (UI/UX)

The web application has a header bar with a title and buttons for:
- Saving configurations
- Loading configurations
- Changing the theme/style of the app

The rest of the app is divided into 4 different blocks (sections of the app in different colors).

Top left is the **computer block** which is used for:
- Adding connections to ROS websockets
- Viewing connection status to each ROS websocket

Bottom left is the **console block**, which is used for:
- Displaying messages based on data from the node server
- Display changes to connection status to the node server
- Display changes to connection status to each ROS websocket (computer)

Top right is the **topics block**, which is used for:
- Adding topics to route between connected ROS websockets (computers)
- The available computer names, topic names, and msg types are select menus or autocomplete for ease of use

Bottom right is the **services block**, which is used for:
- Adding services to route between connected ROS websockets (computers)
- The available computer names, service names, and service types are select menus or autocomplete for ease of use

***

### Handling connections to computers

Information about how the connections to different ROS websockets is handled.

***


### Routing ROSTopics

***

### Routing ROSServices

***

#### Developer Notes
Check out the [Github wiki](https://github.com/ethanweber/ros-multimaster-app/wiki) for more information!


1. In an old version of rosbridge_suite, there is a 10ms delay when sending messages. It's important to use the newest version. I ran into this problem when testing with a XWAM robot with old software in the MERS lab.

