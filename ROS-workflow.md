# My ROS development workflow
Inside my catkin_ws, I source setup.bash first
``` 
source devel/setup.bash
```

![image](https://user-images.githubusercontent.com/42494981/226754262-e1f8b716-8767-49bd-8996-5419a3aee13f.png)

## List of directories
![image](https://user-images.githubusercontent.com/42494981/226754694-eff5c4e5-8553-45ca-926f-f36f8890c9a2.png)

### Include
### launchFolder
### msg
### nodes
* This folder organizes the high level nodes to simplify what is to be called.

![image](https://user-images.githubusercontent.com/42494981/226755335-260f600c-60a0-4edd-bf8a-53e41753950f.png)
In this example, this file is calling the main function in joystick_demo.
Right now this folder is a bit useless I think since roslaunch just looks at src/rover

### src







