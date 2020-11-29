Tested on Ubuntu 18.04, Kernel 5.4, EPICS Base 3.15.8

## Prerequisites:
* git
* docker-ce (https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
* docker compose (https://docs.docker.com/compose/install/)

## User Authentication
1. Follow instructions on https://github.com/wduckitt/React-Automation-Studio-Example-Project-1 to set up User Authentication and create new users

2. When enabling user access rights in `user/pvAccess.json` ensure that users have access to read and write to all pvs. Each pv name must be listed separately, but if multiple pvs stem from the same IOC, you can abbreviate the ending with an *. For example:
```
{"rule":"^pva://avr1:*", "read":true, "write":true}
```
## Creating Custom Components
1. Many of the Example Projects and Components utilize the TestIOC pv names. In any case if you came across a demo or custom component that you would like to utilize as an import in your project I recommend creating a separate file in `ReactApp/src/components/customComponents` by the same name as the original component

2. After you have the file created I recommend copy and pasting the entire code for the component in React-Austomation-Studio and changing the necessary pv components. 

3. One thing to keep in mind when creating custom components, the imports from the original code are set up for React-Automation-Studio not React-Automation-Studio-Example-Project-1 as such you will have to change some of the import statements. 
For example in `React-Automation-Studio/ReactApp/src/components/ControlScreens/TableControlSystem.js` on line 14 you can find:
```
import ControlTable from './Components/ControlTable'
```

When creating a custom component you would have to change the import statement to the correct path for React-Automation-Studio, which would be as follows
```
import ControlTable from 'React-Automation-Studio/components/ControlScreens/Components/ControlTable'
```

4. Once you have edited the file to express the pvs you are using and and changed all the necessary import statements. You can use you new custom component by adding an import statement to your project.
```
import YourCustomComponent from 'components/customComponents/YourCustomComponent'
```