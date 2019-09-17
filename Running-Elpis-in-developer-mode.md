Requires Python3 to install Elpis Python packages.

## 1 Create somewhere to hold the repos

```
mkdir ~/sandbox
cd ~/sandbox
```

## 2 Clone code

2.1. Use two terminal windows. In one, install Elpis and its requirements.

```
git clone https://github.com/CoEDL/elpis.git
cd elpis
```

2.2 In the second, download the Elpis GUI code, install the packages required and build it.

```
git clone https://github.com/CoEDL/elpis-gui.git
cd elpis-gui
npm install
npm run watch
```


## 3 Run 

3.1. To run Elpis while working on local code (so you can use an IDE), we share both the local Elpis and GUI directories into the docker container.

3.2. Your local dir structure must look like this. If your paths are different, update the paths in the docker command in `3.3`.

```
~/sandbox/
    elpis/
    elpis-gui/
```

3.3. This command will start the docker image and share volumes in (use `5000:5000` to access at `localhost:5000` or use `80:5000` to access the site at `localhost`). Adjust the docker image version to suit your needs. Run this command in the terminal window that isn't doing the `npm run watch` command.

```
docker run --rm -it -p 5000:5000/tcp -v ~/sandbox/elpis:/elpis -v ~/sandbox/elpis-gui:/elpis/elpis-gui --entrypoint /bin/bash coedl/elpis:puliima
```

3.4. Install requirements (should only need to do one of these?)

```
sudo pip3 install virtualenv
virtualenv venv
source venv/bin/activate
python setup.py install
```

3.5. In the container, start the server

```
flask run --host=0.0.0.0
```


After making changes to the GUI, `cra-build-watch` will rebuild the app files, but you still need to reload the browser.


## 4 Re-running

4.1. To re-run it,  use the `docker run` command in `3.3`, install requirements in `3.4`, then the flask run command in `3.5`.



---

# 5 Miscellaneous

5.1. To get another window to the running docker container

```
docker exec -it $(docker ps -q) bash
```

5.2. Starting Elpis normally, without sharing volumes

```
docker run --rm -it -p 5000:5000/tcp coedl/elpis:puliima
```


