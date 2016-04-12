Although React is decent at supporting multiple versions of servers, there are always changes and all sorts of problems that can happen. To better help others who run into common issues, this page will be added to with issues and fixes for common problems.

# Paper Spigot Users
Within paper spigot, there are some options that can hinder the way react works. Please ensure that within your paper.yml, you have
 
``` YAML
# Ensure you set this to true
# If it is set to false, react will not be able
# to fix any Redstone related problems.
fire-physics-event-for-redstone: true
```

# Java Version
Although java can be forwards compatible, sometimes there are issues that can happen. One of the most common issues is the way files are processed within React. If you cannot start React (it fails to load), please try to upgrade to the latest java version before reporting your issue.

# Minecraft Version
Here, you can view any compatibility issues with your Minecraft version. X stands for anything. For example, 1.9.x consists of 1.9, 1.9.1, and 1.9.2. 
### 1.9.X
All features of React are supported with Minecraft 1.9.x
### 1.8.X
All features of React are supported with Minecraft 1.8.x
### 1.7.X
All features of react work with Minecraft 1.7.x, however, some features cannot be used at the level of the newer versions of Minecraft such that:
* Maps render very slowly. They work, but it can be difficult to read.
* Monitoring via the Action bar does not work properly. A chat message will be sent instead

# World Edit Version
Please ensure that your world edit version is up to date, as React needs to properly communicate with World Edit to determine lag sources. The current supported version of world edit is 6.1 or later. 

# If all else fails
If all else fails, try the following
1. Delete the React/ folder in the plugins directory, then use /react reload
2. Submit an issue [Here](https://github.com/cyberpwnn/React/issues).
3. Contact the developer on Skype (cyberpwn) or on [Spigot](https://www.spigotmc.org/members/cyberpwn.81187/)