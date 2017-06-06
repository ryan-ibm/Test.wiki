# About PDS

Package Distro Search tool (abbreviated as PDS), allows to perform package search across multiple OS distributions in a single UI interface.

# Steps for setting up PDS application on server

### Step 1: Install pre-requisite dependencies
Note: make sure you are logged in as root user

* RHEL:

        yum install -y python python-setuptools gcc git libffi-devel python-devel openssl openssl-devel cronie apache2
        easy_install pip

* SLES:

        zypper install -y python python-setuptools gcc git libffi-devel python-devel openssl openssl-devel cronie python-xml pyxml apache2 aaa_base apache2-devel tar wget apache2-worker apache2-mod_wsgi
        easy_install pip

* Ubuntu:

        apt-get update
        apt-get install -y python python-pip gcc git python-dev libssl-dev libffi-dev cron python-lxml apache2

**Note:** if "/usr/local/bin" is not part of $PATH add it to the path:

        echo $PATH
        export PATH=/usr/local/bin:$PATH
        echo "export PATH=/usr/local/bin:$PATH" > /etc/profile.d/alternate_install_path.sh

### Step 2: Install Python dependencies libraries

        pip install 'cryptography==1.4' Flask launchpadlib simplejson logging robotframework robotframework-httplibrary


###  Step 3: Checkout the code-base from gitlab, into /opt/ folder

        cd /opt/
        git clone git@github.rtp.raleigh.ibm.com:cinderel-ca/PDS.git
        cd PDS
        git checkout v1.0

Note: In case PDS code is already checked out, but there is a new update to be fetched from repository, it should be updated as

        cd /opt/PDS
        git pull origin master

###  Step 4: (Optional) Custom configuration
Update configuration file at /opt/PDS/src/config/config.py for email and other settings

###  Step 5: Set Environment variables
            
        echo 'export PYTHONPATH=/opt/PDS/src/classes:/opt/PDS/src/config:$PYTHONPATH' > /etc/profile.d/pds.sh

###  Step 6: Copy the init.d script to start/stop/restart PDS application
        chmod 755 -R /opt/PDS/src/setup
        cd /opt/PDS/src/setup
        ./create_initid_script.sh    

###  Step 7: Start the Flask server as below

        service pds start

###  Step 8: Verify that the server is up, by running the application in browser
        http://server_ip_or_fully_qualified_domain_name:port_number/pds
        
        Where port is the application port set in config.py. By default its 5000


Application should be now up and running, there is default package info data bundled with the application. 
The bundled data may be old and out-dated so it needs to be freshly updated at a regular interval. So this can be achieved 
by running data generation script bundled with the application. The scripts can be found at:

        cd /opt/PDS/scripts/distro_scripts

Some of the scripts are platform specific like RHEL, SLES. So in order to generate data for the same those scripts need to be 
executed on same platform.

Alternatively we can even setup docker containers for generating data. Below are the steps for setting up data generation using docker.


# Adding new distributions to the tool:

For adding any distribution following steps needs to be followed:

### 1. Add an entry in file `/opt/PDS/src/distro_data/distros_supported.json` as below:
```diff
@@ -4,6 +4,9 @@
 },{
     "name" : "Debian",
     "versions" : [ "8.0"]
+},{
+    "name" : "<distro_name>",
+    "versions" : [ "<distro_version>"]
 }, {
     "name" : "SUSE Linux Enterprise Server",
     "versions" : [ "12 SP2", "12 SP1", "11 SP4"]
```
`<distro_name>` - is the name of new distribution to be added.

`<distro_version>` - is the distribution version.

### 2. Add data of available packages in JSON format, for the distribution, in below format:
```
[{
    "packageName": "<package_name_1>",
    "updateVersion": "<latest_version_1>"
},{
    "packageName": "<package_name_2>",
    "updateVersion": "<latest_version_2>"
},{
.
.
.
.
},{
    "packageName": "<package_name_n>",
    "updateVersion": "<latest_version_n>"
}]
```

**Here's the sample data:**

```
[{
    "packageName": "ImageMagick-devel",
    "updateVersion": "6.4.3.6-7.20.1"
}, {
    "packageName": "KhmerOS-fonts",
    "updateVersion": "5.0-105.17"
}, {
    "packageName": "KhmerOS-fonts",
    "updateVersion": "5.0-105.17"
}, {
    "packageName": "LibVNCServer",
    "updateVersion": "0.9.1-156.1"
}]
```

**The data file above should be named in following convention in folder `/opt/PDS/src/distro_data/`:**

    <distro_name>_<distro_version>_Package_List.json

`<distro_name>` - is distribution name in upper case.

`<distro_version_1>` - is the distribution version that gets added.

**Here's sample file naming:**

    SUSE_LINUX_ENTERPRISE_SERVER_11_SP4_Package_List.json

### 3. Restart PDS application and new distribution changes will be visible on UI.

    service pds restart


# (Optional) Advance setup for using docker containers to update package data

## Step 1: Install docker

**For RHEL:**

For installing docker refer [Install docker on RHEL](http://www.ibm.com/developerworks/linux/linux390/docker.html)

**For SLES:**

        zypper install docker

**For Ubuntu:**

        apt-get install docker

### Step 2: Get the docker image from the repo for ubuntu/debian
**For RHEL:**

Refer [Creating RHEL Base Images](http://containerz.blogspot.in/2015/03/creating-base-images.html) to create image.

**For SLES:**

Refer [Creating SLES Base Images](https://www.suse.com/documentation/sles-12/book_sles_docker/data/book_sles_docker.html) 
for creating pre-built images from Repo.

**For Ubuntu/Debian:**

As the data will be directly fetched using launchpadlib API no need for docker containers.

### Step 3: Create docker container for all above distros and version, in running state

        docker run -m 512M --name <os-name-with-version> -it <image-id> /bin/bash

    e.g. of `<os-name-with-version>` SLES_11, SLES_12, RHEL_6_8, RHEL_7_1, RHEL_7_2
    The above naming convention is needed, as the mapping for fetching data is dependent on same.

### Step 4: Sync the source code from host with the docker container at location /opt/ so that every container has its own copy of PDS code

        docker cp /opt/PDS <os-name-with-version>:/opt/PDS
        
    e.g. of `<os-name-with-version>` SLES_11, SLES_12, RHEL_6_8, RHEL_7_1, RHEL_7_2    

### Step 5: Update the crontab entry from crontab.txt based on distros in container
Enable crontab entry on containers:

**For RHEL 6.8:**

        crontab -e

and paste following line

        40 11 * * *  /opt/PDS/src/scripts/distro_scripts/getPackageInfoRHELUsingYUM.sh RHEL_6_8 &

**For RHEL 7.1:**

        crontab -e

and paste following line

        40 11 * * *  /opt/PDS/src/scripts/distro_scripts/getPackageInfoRHELUsingYUM.sh RHEL_7_1 &
    
**For RHEL 7.2:**

        crontab -e

and paste following line

        40 11 * * *  /opt/PDS/src/scripts/distro_scripts/getPackageInfoRHELUsingYUM.sh RHEL_7_2 &
    
**For SLES 11:**

        crontab -e

and paste following line

        40 11 * * *  /opt/PDS/src/scripts/distro_scripts/getPackageInfoSLESUsingZypper.sh SLES_11 &
    
**For SLES 12/SLES 12-sp1:**

        crontab -e

and paste following line

        40 11 * * *  /opt/PDS/src/scripts/distro_scripts/getPackageInfoSLESUsingZypper.sh SLES_12 &

### Step 6: Update the crontab entry from crontab.txt based on HOST for all distros.

        crontab -e

and paste following line

        40 11 * * 2  /opt/PDS/src/scripts/distro_scripts/fetchDataFromDockerAndArchiveOld.sh RHEL_7_2 &
        40 11 * * 2  /opt/PDS/src/scripts/distro_scripts/fetchDataFromDockerAndArchiveOld.sh RHEL_7_1 &
        40 11 * * 2  /opt/PDS/src/scripts/distro_scripts/fetchDataFromDockerAndArchiveOld.sh RHEL_6_8 &
        40 11 * * 2  /opt/PDS/src/scripts/distro_scripts/fetchDataFromDockerAndArchiveOld.sh SLES_11 &
        40 11 * * 2  /opt/PDS/src/scripts/distro_scripts/fetchDataFromDockerAndArchiveOld.sh SLES_12 &
        40 11 * * 1  python /opt/PDS/src/scripts/distro_scripts/getPackageInfoUsingLaunchpad.py ubuntu &
        40 11 * * 1  python /opt/PDS/src/scripts/distro_scripts/getPackageInfoUsingLaunchpad.py debian &
        40 17 * * 1  python /opt/PDS/src/scripts/distro_scripts/data_verification.py.py &