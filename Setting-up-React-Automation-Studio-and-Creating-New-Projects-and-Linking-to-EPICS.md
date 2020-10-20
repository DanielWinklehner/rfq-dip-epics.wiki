Tested on Ubuntu 18.04, Kernel 5.4, EPICS Base 3.15.8

## Prerequisites:
* git
* docker-ce (https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
* docker compose (https://docs.docker.com/compose/install/)

## Installing React Automation Studio
1. Follow instructions on https://github.com/wduckitt/React-Automation-Studio-Example-Project-1 to install the React Automation Studio Example Project

2. Before running React Automation Studio ensure that docker is running.
```bash
$ systemctl start docker
```

3. Compile the production version of React Automation Studio with the Style Guide.
```bash
$ docker-compose -f docker-compose-prod-with-demoioc.yml up
```

## Linking a remote EPICS to React Automation Stuido
1. Open the example.env file and copy its contents into .env

2. At the top of of the .env file add the line replacing ADD_YOUR_IPs with the IP address of the server that is running EPICS:
```
EPICS_CA_ADDR_LIST="0.0.0.0:8001 0.0.0.0:8002 ADD_YOUR_IPs"
```

3. Check if you can access the remote EPICS
```bash
$ docker ps
```
Find the conatinerId for stagingpvserver
```bash
$ docker exec -it <containerId> bash
/pvServer# echo $EPICS_CA_ADDR_LIST
```

## Creating new Projects
1. Create a new folder in `ReactApp/src/components/Staging` called `TestProject`. Inside the folder create a file called `TestProject.js`. Copy the contents of `Example.js` from the Example folder into `TestProject.js`.

2. Inside the test project folder create two projects called `TestProject1.js` and `TestProject2.js` and copy `Example2.js` from the Example folder into both.

3. Navigate back into `TestProject.js` remove lines 67-69 and change lines 59 and 62 to:
* Line 59:`<Button  fullWidth   className= {classes.button} component={Link} to="/TestProject1" color="primary" variant='contained'>  Test Project 1 </Button>`
* Line 62:`<Button  fullWidth   className= {classes.button} component={Link} to="/TestProject2" color="primary" variant='contained'>  Test Project 2 </Button>` 


4. Open `Staging.js`. After line 60 add the lines:
```
<Grid item xs={12}  >
     <Button fullWidth className={classes.button} component={Link} to="/TestProject" color="primary" variant='contained'>  Test Projects</Button>
</Grid>
``` 

5. Open `Routes.js`. After line 26 add the lines:
```
import TestProject from './components/staging/TestProject/TestProject ';
import TestProject1 from './components/staging/TestProject/TestProject1';
import TestProject2from './components/staging/TestProject/TestProject2';
``` 

6. After line 94 add the lines:
```
<Route path="/TestProject" component={TestProject} />
<Route path="/TestProject1" component={TestProject1} />
<Route path="/TestProject2" component={TestProject2} />
``` 

## Altering Test Projects 1 and 2 to create and Input/Output for the EPICS PVs
1. Open `TestProject1.js`. Remove line 52. Change line 50 and 51 to:
```
<TextInput
pv='pva://PV_name' 
```
Replace PV_name with the name of your input PV. Repeat for `TestProject2.js` with different PVS.

2. Copy lines 49-57 and paste them below line 57. Change line 60 and 61 to:
```
<TextOutput
pv='pva://PV_name' 
```
Replace PV_name with the name of your output PV. Repeat for `TestProject2.js` with different PVS.

3. After line 9 add the lines:
```
import TextInput from 'React-Automation-Studio/components/BaseComponents/TextInput.js'
import TextOutput from 'React-Automation-Studio/components/BaseComponents/TextOutput.js'
```
Repeat for `TestProject2.js`

## Compile the Development Version of React Automation Studio
1. Make sure no other Docker is running.
```bash
$ docker-compose -f docker-compose-prod-with-demoioc.yml down
$ docker stop $(docker ps -aq)
```

2. Compile the development version. You can access the development version on `localhost:3000`.
```bash
$ docker-compose -f docker-compose-dev.yml up
```

## WSL Modifications
1. Check that you have WSL 2 running. If WSL 1 is running set the version to WSL 2.
```bash
C:\WINDOWS\system32> wsl -l -v
C:\WINDOWS\system32> wsl --set-version Ubuntu-18.04 2
```
2. WSL does not allow for systemd; docker commands must be modified accordingly.
```bash
$ service docker <Command>
```