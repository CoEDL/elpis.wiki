Requires Python3 to install Elpis Python packages.

## 1. Create an experiment folder to hold the repos

```
mkdir ~/sandbox
cd ~/sandbox
```

## 2. Clone code from the source 

***Use two terminal windows - For Elpis & Epis-GUI directories respectively.***

### 2.1. Terminal-1: Install Elpis and its requirements. Navigate to *elpis* as **pwd**

```
git clone https://github.com/CoEDL/elpis.git
cd elpis
```

### 2.2. Terminal-2: Install Elpis-GUI and its requirements. Navigate to *elpis-gui* as **pwd**

```
git clone https://github.com/CoEDL/elpis-gui.git
cd elpis-gui
```

2.2.1. Install the packages required and build it, in the *elpis-gui* terminal.
```
npm install
npm run watch
```

The **elpis-gui** termninal will now remain locked in webpack watch for the rest of the session.

After making changes to the GUI, `cra-build-watch` will rebuild the app files, but you still need to reload the browser.

Note: The rest of the instructions will go into the *elpis terminal*


### 2.3 Launch the Docker container

To run Elpis while working on local code (so you can use an IDE), we share both the local Elpis and GUI directories into the docker container.

Command 2.3.1 will encase the *elpis_gui* directory into *elpis*, which will now be the home directory.

Your local dir structure must look like this. If your paths are different, update the paths in the docker command in `2.3.1.`.

```
~/sandbox/
    elpis/
    elpis-gui/
```

This command will start the docker image and share volumes in (use `5000:5000` to access at `localhost:5000` or use `80:5000` to access the site at `localhost`). Adjust the docker image version to suit your needs. Run this command in the terminal window that isn't doing the `npm run watch` command (elpis terminal).

```
2.3.1.

docker run --rm -it -p 5000:5000/tcp -v ~/sandbox/elpis:/elpis -v ~/sandbox/elpis-gui:/elpis/elpis-gui --entrypoint /bin/bash coedl/elpis:puliima
````


### 2.4. Activate Virtual Env (required by the *elpis* package) in the elpis terminal.

```
       apt-get install python3-venv
       python3 -m venv venv
       source venv/bin/activate
```
OR
```
       pip3 install virtualenv
       virtualenv venv
       source venv/bin/activate
```


### 2.5. Install prerequisites 

The package and dependency requirements are listed in ~/elpis/requirements.txt. The script to install:

```
python setup.py install
```


### 2.6. Validate versions of the support software & packages required within the **venv**

```
python --version

flask --version
```

## 3. Run the Server


### 3.1. In the container (elpis terminal), start the server

```
flask run --host=0.0.0.0
```

After booting the server, in dev mode, we need to manually connect to the server front-end in the browser:

```
url: 
      http://localhost:5000 
```


## 4. Re-running

### 4.1. To re-run it

Use the `docker run` command in `3.3`, install requirements in `3.4`, then the flask run command in `3.5`.


---

## 5. Miscellaneous

### 5.1. To get another window to the running docker container

```
docker exec -it $(docker ps -q) bash
```

### 5.2. Starting Elpis normally, without sharing volumes

```
docker run --rm -it -p 5000:5000/tcp coedl/elpis:puliima
```

### 5.3. Resetting the server GUI

Click on the *ELPIS* logo located on the top-left corner of the GUI; which takes us to the home page.
Click the **reset** Button.

Also, 
If you need to reset after training and start over, navigate to:
```
~/elpis/state
```
and delete the state folder prior to resetting the server via GUI.




