# Build Docker image

Start an ec2 instance
    - make a new key pair, download key pair
    - change permissions `chmod 0600 ~/Downloads/key-name.pem`
    - once it has started, get public dns eg

```
ec2-18-219-48-197.us-east-2.compute.amazonaws.com
ec2-18-209-62-74.compute-1.amazonaws.com

```

Connect to it

```
ssh -i ~/Downloads/ben-mbp-c5-18xlarge.pem ec2-user@ec2-54-175-44-200.compute-1.amazonaws.com

```

Install stuff

```
sudo yum update -y
sudo yum install -y docker
sudo service docker start
```

Set permission for docker user (just one, depends which machine)

```
sudo usermod -aG docker ubuntu
sudo usermod -aG docker ec2-user
```

Install git and helpers

```
sudo yum install -y git
sudo yum -y groupinstall "Development Tools"
```

needed ?? (from Brandons doc)
sudo apt install unzip #Dependency for kaldi
sudo apt install sox #Also dependency for kaldi

Sign out then ssh back in (to get updated user privileges)

Check docker installed ok with `docker info`

```
sudo git clone --depth=1 https://github.com/CoEDL/elpis.git
```

Start a screen session to run the build in the background.
    - detach with `control-a d` note the lowercase!
    - in the main shell, list running screens with `screen -ls`
    - reattach with `screen -r`
    - if there are multiple running screens use `screen -r ID`
    - kill screen session by connecting, then kill it
        ```
        screen -r ID
        control-A
        :quit
        ```

```
screen
```



Now build the docker image

```
cd elpis
sudo docker build --cpuset-cpus "0-71" --tag coedl/elpis:puliima .
docker login
docker push coedl/elpis:puliima
```



create a VM
In the main menu navigate to the Compute Engine VM Instances and create a new instance, setting machine configurations as required. The elpis-puliima project has an instance template which can be used.

add the startup script https://bit.ly/33G1g1b to load elpis

Login to GCP and go to VM instances under Compute Engine
Click on respective VM to be cloned
On top, you will see a clone button

Provisioning isn't instant. It can take 5-10 minutes for an instance to be accessible.



# Helpful guides

http://www.messor.com/increase-disk-size-for-an-ec2-instance-in-aws/

