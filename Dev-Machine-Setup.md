Here's what you need to do to get Azure IoT Edge Dev Tool (aka `iotedgedev`) running on your dev machine. If you are using a separate Edge device, like a Raspberry Pi, you do not need to run all of these steps on your IoT Edge device, you can just use `iotedgectl` directly on the device. See the [IoT Edge Device Setup](iot-edge-device-setup) wiki page for more information on setting up your Edge device.

> Note: See the ["Test Coverage"](test-coverage) wiki page to see what the IoT Edge Dev Tool has been tested with.

#### IoT Edge Dev Container
You can use the IoT Edge Dev Tool container to avoid having to install all the dependencies on your local dev machine.  

> (Only runs on Linux Containers at this time. Windows Container support coming soon.)

1. Install **[Docker](https://docs.docker.com/engine/installation/)**

1. Run Container

    > Your iotedgedev files will be saved to the /iotedge directory on your host machine.

    **Windows**
    ```
    mkdir c:\temp\iotedge
    docker run -ti -v /var/run/docker.sock:/var/run/docker.sock -v c:/temp/iotedge:/home/iotedge microsoft/iotedgedev
    ```

    **Linux**
    ```
    sudo mkdir /home/iotedge
    docker run -ti -v /var/run/docker.sock:/var/run/docker.sock -v /home/iotedge:/home/iotedge microsoft/iotedgedev
    ``` 

1. Change to the `/iotedge` directory:

    `cd /iotedge`

1. Skip all the install steps below and jump to the [Usage](usage) wiki page.

#### Local Dev Machine Setup

> You don't need to do this if you are running the container as described in the previous step.

1. Install **[Docker](https://docs.docker.com/engine/installation/)**
    - Windows    
        - Switch to Linux Containers if you are running Windows.

    - Windows Subsystem for Linux (WSL)

        > Here's a video that shows you how to setup WSL: https://www.youtube.com/watch?v=k5ZtTmHgs_8

        1. **Do not** install Docker in WSL, you can use Docker on your Windows machine by modifying the path.
        1. In Docker Settings/General, Check "Expose Daemon on tcp:// without TLS"
        1. Execute the following in a Bash terminal. This will make `docker` available in your Bash terminal.
            
            ```
            echo "PATH=\"$PATH:$HOME/bin:$HOME/.local/bin:/mnt/c/Program\ Files/Docker/Docker/resources/bin\"" >> ~/.bashrc
            echo "alias docker=docker.exe" >> ~/.bashrc
            echo "alias docker-machine=docker-machine.exe" >> ~/.bashrc
            echo "alias docker-compose=docker-compose.exe" >> ~/.bashrc
            echo "export DOCKER_HOST='tcp://localhost:2375'" >> ~/.bashrc
            source ~/.bashrc

            sudo sh -c "echo Defaults  env_keep += \"DOCKER_HOST\" >> /etc/sudoers.d/docker"
            ```
    - Linux
        - We've seen some issues with docker.io. If Edge doesn't run for you, then try installing Docker CE directly instead of via docker.io. Use the [CE install steps](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-docker-ce), or use the [convenience script](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-using-the-convenience-script).
        
1. Install **Python 2.7+ or Python 3.6+**
    - Windows - [Install from Python's website](https://www.python.org/downloads/)
    - Linux - `sudo apt install python-pip` or `sudo apt install python3-pip`
    
1. Install [Azure CLI 2.0](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)

1. Install [Azure CLI IoT Extension](https://github.com/Azure/azure-iot-cli-extension/)

    - New Install: `az extension add --name azure-cli-iot-ext`
    - Update Install: `az extension update --name azure-cli-iot-ext`

1. Install [Node.js](https://nodejs.org/en/download/)

    - Node.js is required for the `iotedgedev monitor` command, which uses the Node.js package: `iothub-explorer monitor-events`. Node.js won't be required soon as the monitor-events functionality is currently being ported to the Az IoT Extension. 

1. Install Node.js Packages

    Install the following packages: [iothub-explorer](https://www.npmjs.com/package/iothub-explorer) and [tree-kill](https://www.npmjs.com/package/tree-kill).
    
    Execute the following commands to install the packages.
    
    ```
    npm i -g iothub-explorer
    npm i -g tree-kill
    ``` 
        
1. Install **System Dependencies**

    > You can also run under a Python Virtual Environment.  See the [Python Virtual Environment Setup](python-virtual-environment-setup) instructions page for details on how to set that up.

    1. System Dependencies
        1. Mac:
            ```
            sudo easy_install pip
            brew install libffi
            ```

        1. Raspberry Pi:
            ```
            sudo pip install --upgrade setuptools pip
            sudo apt install python2.7-dev libffi-dev libssl-dev -y
            ```
1. Install **`iotedgedev`**

    > You do not need to run this on the IoT Edge device. See the [IoT Edge Device Setup](iot-edge-device-setup) page for more information on setting up your IoT Edge device.

    ```
    pip install iotedgedev
    ```  
1. Install **[.NET Core SDK](https://www.microsoft.com/net/download)** (for C# module and C# Azure Functions module development only)
    - You need .NET Core SDK 2.1 or later to run it on ARM.

1. Install **[Cookiecutter](https://github.com/audreyr/cookiecutter)** (for Python module development only): `pip install -U cookiecutter`

1. Install **[Yeoman](http://yeoman.io/) and [Azure IoT Edge Node.js module generator](https://github.com/Azure/generator-azure-iot-edge-module)** (for Node.js module development only): `npm i -g yo generator-azure-iot-edge-module`