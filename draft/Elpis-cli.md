# Using the Python API on CLI

Make a local directory with
- letter to sound file and
- your training data
- untranscribed audio file.

```
~/Desktop
    └── recordings
       ├── letter_to_sound.txt
       ├── transcribed
       │   ├── 1.eaf
       │   ├── 1.wav
       │   ├── 2.eaf
       │   └── 2.wav
       └── untranscribed.wav
```

start a docker container
- sharing your local recordings directory with the container
- setting the working dir to the cli exmaple script

```
docker run --rm -it -p 5000:5000/tcp -v ~/Desktop/recordings:/recordings --entrypoint /bin/bash coedl/elpis:puliima
```

get latest with
```
git pull
```

Prepare for using the cli
This installs elpis as an operating system site package

Do this for once-off run
```
python setup.py install
```


in the terminal, run the python script. it will look in the folder you gave, and train a system based on the audio and text files it finds

```
python examples/cli/cli.py
```

rerunning, clear the last session with (TODO, make the cli python file reset each run, or handle multiple sessions better)
```
rm -rf state
```



## Dev notes

python setup.py develop # do this if you are developing
