# Developing in VSCode

Developing Elpis can be difficult at times as it relies on the Kaldi speech recognition toolkit and the need to run the software in a Docker container. This Docker container enables anyone to run Elpis but it also adds a barrier to quality development experience as the python runtime and the code base are all on the container and not easily accessible on the local OS.

In the past, developers mounted volumes, exposed ports and ran commands in terminals connected to the docker image. With Elpis changing frequently, all these commands change as well and it is easy to lose track.

This tutorial aims to bring about the best possible development experience by setting up the VSCode editor to enable:
* Python linting
* Debugging with breakpoints and variable watching
* IntelliSense
* Unit testing
* Simple terminal access to the Docker container

This works by using VSCode extensions that install another layer on-top of the Elpis image that runs a VSCode server that allows the editor access to the Python runtime and seamless access to the container.

![s](assets/dev-in-vscode/architecture-containers.png)
(ref 1)

## 1. Install Docker and VSCode

Download VSCode ([Link](https://code.visualstudio.com/)).

Make a Docker account and download docker ([Link](https://hub.docker.com)).

## 2. Install Extensions

Open VSCode, then open the Extentions pannel on the left side bar. In the search box at the top of the pannel, search for and install:
 * Docker
 * Python
 * Remote - Containers
 * Remote - SSH
 * Remote - SSH: Editing Configuration Files
 * Remote - SSH: Explorer
 * Remote - WSL (if your working on windows)

![VSCode Extentions](assets/dev-in-vscode/vsc-extentions.png)

## 3. Add `devcontainer.json`

In the root Elpis project directory, create a folder called `.devcontainer`. In `.devcontainer` create a file called `devcontainer.json`, which specifies how the VSCode editor will connect to the Docker container. The file contents are:

```json
{
	"name": "Elpis Dev Container",
	// Sets the run context to one level up instead of the .devcontainer folder.
	"context": "..",
	"dockerFile": "../Dockerfile",
	// The optional 'runArgs' property can be used to specify additional runtime arguments.
	"runArgs": [
		"-v", "/path/to/elpis/recordings:/recordings",
		"-v", "/path/to/elpis-gui:/workspaces/elpis/elpis-gui",
		"-p", "5000:5000/tcp"
	],

	// Use 'settings' to set *default* container specific settings.json values on container create. 
	// You can edit these settings after create using File > Preferences > Settings > Remote.
	"settings": { 
		// This will ignore your local shell user setting for Linux since shells like zsh are typically 
		// not in base container images. You can also update this to an specific shell to ensure VS Code 
		// uses the right one for terminals and tasks. For example, /bin/bash (or /bin/ash for Alpine).
		"terminal.integrated.shell.linux": "/bin/zsh",
		"python.pythonPath": "/workspaces/elpis/venv/bin/python",
		"python.linting.pylintEnabled": true,
		"python.linting.pylintPath": "/workspaces/elpis/venv/bin/pylint",
		"python.linting.enabled": true
	},
	// Add the IDs of extensions you want installed when the container is created in the array below.
	"extensions": [
		"ms-python.python"
	],

	"postCreateCommand": [
		"sh","/workspaces/elpis/.devcontainer/setup.sh"
	]
}
```

Change `/path/to/...` with the values to the correct paths to the recordings directory (should contain `transcribed`, `untranscribed` and a few other files) and the elpis-gui directory. The paths must be absolute, not relative, e.g. `/Users/username/Desktop/abui-recordings`. 

Note that the Elpis directory is `/workspaces/elpis/`. This is because VSCode server need to mounts the project in a known location.

At the end of the JSON file, the `"postCreateCommand"` option specifies commands to run at the end of the container creation. The command file `setup.sh` does not exist so inside the `.devcontainer` directory, make a new file called `setup.sh` and add the following:
```bash
# Refreash the GUI
rm -rf /workspaces/elpis/elpis-gui/node_modules
cd /workspaces/elpis/elpis-gui
npm install
npm run build

# Create a freash python env
cd /workspaces/elpis
rm -rf cd /workspaces/elpis/venv
python3 -m venv venv

# Install required libraries
pip install wheel               # resolves error when using pip
pip install pylint              # linter for VSCode
pip install -r requirements.txt # libraries for Elpis
pip install pytest==5.0.1       # Bug in VSCode testing requires this specific version

# Install Elpis
python setup.py develop
```

## 4. Edit the Dockerfile

The `Dockerfile` needs to be modified to allow our setup script to create the environment. Don't commit the docker file. We only need to be concerned with lines below 120 in the Dockerfile:
```Dockerfile
#######################################################################
# Dockerfile to build Kaldi (speech recognition engine container      #
# image - based on Ubuntu + SRILM                                     #
#######################################################################

FROM ubuntu:18.04

########################## BEGIN INSTALLATION #########################

RUN apt-get update && apt-get install -y  \
    autoconf \
    automake \
    libtool-bin \
    make \
    gcc \
    g++ \
    gfortran \
    git \
    subversion \
    curl \
    wget \
    libjson-c3 \
    libjson-c-dev \
    zlib1g-dev \
    bzip2 \
    gsl-bin libgsl-dev \
    libatlas-base-dev \
    glpk-utils \
    libglib2.0-dev

# Python 2.7 required for building Kaldi
RUN apt-get update && apt-get install -y  \
    python2.7 \
    python-pip \
    python-yaml \
    python-simplejson \
    python-gi && \
    pip install ws4py==0.3.2 && \
    pip install tornado && \
    ln -s /usr/bin/python2.7 /usr/bin/python ; ln -s -f bash /bin/sh

# Add sox and graphviz for kaldi, vim and nano to edit scripts
RUN apt-get update && apt-get install -y \
    sox \
    graphviz \
    vim \
    zsh \
    unzip \
    tree \
    ffmpeg

# Get and Build Kaldi
WORKDIR /

RUN echo "===> install Kaldi (latest from source)"  && \
    git clone https://github.com/kaldi-asr/kaldi && \
    cd /kaldi/tools && \
    make && \
    ./install_portaudio.sh && \
    cd /kaldi/src && ./configure --mathlib=ATLAS --shared  && \
    sed -i '/-g # -O0 -DKALDI_PARANOID/c\-O3 -DNDEBUG' kaldi.mk && \
    make depend  && make && \
    cd /kaldi/src/online2 && make depend && make && \
    cd /kaldi/src/online2bin && make depend && make

COPY deps/srilm-1.7.2.tar.gz /kaldi/tools/srilm.tgz

WORKDIR /kaldi/tools

RUN apt-get install gawk && \
    chmod +x extras/* && \
    ./extras/install_liblbfgs.sh && \
    ./extras/install_srilm.sh && \
    chmod +x env.sh && \
    source ./env.sh

RUN apt-get install -y libssl-dev libsqlite3-dev libbz2-dev

WORKDIR /tmp

# Add python 3.6
RUN wget https://www.python.org/ftp/python/3.6.6/Python-3.6.6.tgz && \
    tar xvf Python-3.6.6.tgz && \
    cd Python-3.6.6 && \
    ./configure --enable-optimizations --enable-loadable-sqlite-extensions && \
    make -j8 build_all && \
    make altinstall

# Add python packages and their dependencies
RUN apt-get install -y python3-dev python3-pip python3-certifi python3-venv

# Add a task runner
RUN curl -s https://taskfile.org/install.sh | sh && mv ./bin/task /bin/

# Add jq
RUN wget https://github.com/stedolan/jq/releases/download/jq-1.5/jq-linux64 && \
    chmod +x jq-linux64 && \
    mv jq-linux64 /usr/local/bin/jq

# Add node, npm and xml-js
RUN apt-get install -y nodejs build-essential npm && \
    #ln -s /usr/bin/nodejs /usr/bin/node && \
    npm install -g xml-js

# Add moustache templates as mo
RUN curl -sSO https://raw.githubusercontent.com/tests-always-included/mo/master/mo && \
    chmod +x mo && \
    mv mo /usr/local/bin

# Clean up package manager
RUN apt-get clean autoclean

# Oh-My-Zsh
RUN apt-get install zsh
RUN chsh -s /usr/bin/zsh root
RUN cd /tmp && sh -c sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)" "" --unattended
RUN echo "ZSH_THEME=\"agnoster\"" >> ~/.zshhrc

# Add random number generator to skip Docker building cache
ADD http://www.random.org/strings/?num=10&len=8&digits=on&upperalpha=on&loweralpha=on&unique=on&format=plain&rnd=new /uuid

# # Elpis
# WORKDIR /
# RUN git clone --depth=1 https://github.com/CoEDL/elpis.git

# # Elpis GUI
# WORKDIR /elpis
# RUN git clone --depth=1 https://github.com/CoEDL/elpis-gui.git

# # Example data
# WORKDIR /tmp
# RUN git clone --depth=1 https://github.com/CoEDL/toy-corpora.git


RUN echo "FLASK_ENV=development" >> ~/.zshrc
RUN echo "FLASK_APP=elpis" >> ~/.zshrc
RUN echo "export LC_ALL=C.UTF-8" >> ~/.zshrc
RUN echo "export LANG=C.UTF-8" >> ~/.zshhrc

# Move ENV lines up. Putting here for now so I can build on top of cached builds
ENV FLASK_ENV='development'
ENV FLASK_APP='elpis'
ENV LC_ALL=C.UTF-8
ENV LANG=C.UTF-8

# WORKDIR /elpis/elpis-gui
# RUN npm install && \
#     npm run build

WORKDIR /workspaces/elpis
ENV VIRTUAL_ENV=/workspaces/elpis/venv
RUN /usr/bin/python3 -m venv $VIRTUAL_ENV
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

# RUN pip install wheel && pip install pylint
# && pip install -r requirements.txt && python setup.py develop
# RUN pip3.6 install wheel && python setup.py develop

# ENTRYPOINT ["flask", "run", "--host", "0.0.0.0"]

EXPOSE 5000:5000
```

## 5. Re-open VSCode in the Container

We are now ready to open the VSCode in the container. The first time this happens, Docker will need to build the container from the beginning. For Elpis this usually takes two hours. This build will only have to happen once. To start, click the little green box in the bottom left-hand corner then select "Reopen in Container" or if you reopen the editor, a notification will pop up with the same option.

![Reopen in container](assets/dev-in-vscode/vsc-reopen-in-con.png)

Notice the little green box now specifies that the editor is open in a docker container:

![VSCode in container](assets/dev-in-vscode/vsc-in-container.png)

## 6. Setup Python Development Environment

The `setup.sh` does all the hard work of installing linters and testing software...

### 6.1 Install the Python Extension

Navigate to the extensions panel on the left bar once again and search for the Python extension. You'll notice that it must be installed again, but this time, it must be installed on the remote VSCode server. Click to install it. After installing, reload the editor (the install button will have turned into a blue reload button).

![Install Python](assets/dev-in-vscode/vsc-install-python.png)

### 6.2 Settings

In the root project directory, create a `.vscode` directory, in that crate a `settings.json` file with the following contents:
```json
{
    "terminal.integrated.shell.linux": "/bin/zsh",
    "python.pythonPath": "/workspaces/elpis/venv/bin/python3",
    "python.linting.pylintEnabled": true,
    "python.linting.pylintPath": "/workspaces/elpis/venv/bin/pylint",
    "python.linting.enabled": true,
    "python.testing.pytestArgs": [],
    "python.testing.unittestEnabled": false,
    "python.testing.nosetestsEnabled": false,
    "python.testing.pytestEnabled": true
}
```

This will enable the python extension, debugging, linting and unit testing facilities.

### 6.3 Run Config

Going one step further, we can setup some default run configurations so that when `F5` is pressed, the server and is debuggable from within the editor. To crate a run config to start the server, in the `.vscode` directory, create a new file called `launch.json` with the following contents:
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Flask",
            "type": "python",
            "request": "launch",
            "module": "flask",
            "env": {
                "FLASK_APP": "elpis",
                "FLASK_ENV": "development",
                "FLASK_DEBUG": "0"
            },
            "args": [
                "run",
                "--host","0.0.0.0",
                "--port","5000",
                "--no-debugger",
                "--no-reload"
            ],
            "jinja": true
        }
    ]
}
```

Now press `F5` (or the play button) and see the server run. Try using breakpoints to pause the server at a line of code. Try the `elpis/elpis/__init__.py` file pause the program around line 72 on the print statement in the index function. To get the server to pause you will need to open a browser and load `0.0.0.0:5000` to run that section of code.

## 6.4 Terminal

Notice that when you press `ctrl-\`` the terminal that opens is in the container.

## 7. End

Now you have an environment that is well connected within the container and can do all the following:

* Python linting
* degbugging with breakpoints and variable watching
* intelliSense
* unit testing
* Simple terminal access to the Docker container

The End.

## Updates to make to this tutorial

This section concerns the updates this document requires in the future.

- Add an optional environment variable that can be switched in the devcontainer.json so that the user does not have to edit the Dockerfile in section 4.
- Describe what `"runArgs"`, `"settings"`, `"extensions"` and `"postCreateCommand"` do in section 3.
- Investigate `"workspaceMount"` and `"workspaceFolder"` options to change the workspace path in section 3.
- Explain caching in section 5.
- Section 6.2 may require the openning of a python file for the extension to be activated.

## References

1. [Visual Studio Code - Developing inside a Container](https://code.visualstudio.com/docs/remote/containers)