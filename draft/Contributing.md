## Create somewhere to hold the repos

```
mkdir ~/sandbox
cd ~/sandbox
```

## Clone code

The gui uses `cra-build-watch` to generate a build folder on disk while developing, but cra-build-watch v1.4.1 requires react-scripts v2.1.1, so change package json with old values if needed before installing npm modules.

```
git clone git@github.com:CoEDL/elpis.git
cd elpis
npm install

git clone git@github.com:CoEDL/elpis-gui.git
cd elpis-gui
npm install
```


## Build the gui

See note above about cra-build-watch versions. TODO: Check why current versions are not working (missing components). Maybe webpack config problem with paths?

```
npm run watch
```


## Run docker, share both volumes into /elpis

Should have local dir structure like this if you want to work on both the Flask server and the GUI

```
~/sandbox/
    elpis/
    elpis-gui/
```

Run docker image and share volumes in (use `5000:5000` to access at `localhost:5000` or use `80:5000` to access the site at `localhost`). Adjust the docker image tag to suit your needs.

```
docker run --rm -it -p 5000:5000/tcp -v ~/sandbox/elpis:/elpis -v ~/sandbox/elpis-gui:/elpis/elpis-gui --entrypoint /bin/bash coedl/elpis:puliima
```

In the container, start the server

```
flask run --host=0.0.0.0
```


After making changes to the GUI, reload the browser.




# MISC . . . . . . . . . . . . . . . . . . . . . . . . . 

To get another window to the running docker container

```
docker exec -it $(docker ps -q) bash
```

Shouldn't need to do these!

```
VIRTUAL_ENV=/elpis/venv
/usr/bin/python3 -m venv $VIRTUAL_ENV
PATH="$VIRTUAL_ENV/bin:$PATH"
pip3.6 install wheel && python setup.py develop
```

Starting without sharing volumes

```
docker run --rm -it -p 5000:5000/tcp --entrypoint /bin/bash coedl/elpis:puliima
```



