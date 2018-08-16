Here is what you need to do to get Azure IoT Edge Dev Tool (aka `iotedgedev`) running on your dev machine manually.

If you are using a separate Edge device, like a Raspberry Pi, you do not need to run all of these steps on your IoT Edge device, you can install and setup Edge runtime directly on the device. See the [Edge Device Setup](edge-device-setup) wiki page for more information on setting up your Edge device.

> Note: See the ["Test Coverage"](test-coverage) wiki page to see what the IoT Edge Dev Tool has been tested with.

1. Install **[Docker](https://docs.docker.com/engine/installation/)**
    - Windows    
        > Be sure to check whether you are running in Linux container mode or Windows container mode.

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
        - By default, you need `sudo` to run `docker` commands. If you want to avoid this, please follow the [post-installation steps for Linux](https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user).
        
1. Install **Python 2.7+ or Python 3.6+** and **pip** (Python 3.6 is preferred)
    - Windows - [Install from Python's website](https://www.python.org/downloads/)
    - Linux - `sudo apt install python-pip` or `sudo apt install python3-pip`
    
1. Install **[Azure CLI 2.0](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)**

1. (Python >= 3.5 only) Install **[Azure CLI IoT extension](https://github.com/Azure/azure-iot-cli-extension/)**

    - New Install: `az extension add --name azure-cli-iot-ext`
    - Update Install: `az extension update --name azure-cli-iot-ext`

1. (Python < 3.5 only) Install **[Node.js](https://nodejs.org/en/download/)** and the **`iothub-explorer`** package

    - For Python < 3.5 users, Node.js is required for the `iotedgedev monitor` command, which uses the Node.js package: `iothub-explorer monitor-events`.
    - Install `iothub-explorer` package: `npm i -g iothub-explorer`
        
1. Install extra system dependencies

    1. macOS:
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

    > You do not need to run this on the Edge device. See the [Edge Device Setup](edge-device-setup) page for more information on setting up your Edge device.

    > You can also run under a Python Virtual Environment.  See the [Python Virtual Environment Setup](python-virtual-environment-setup) instructions page for details on how to set that up.

    ```
    pip install -U iotedgedev
    ```

1. (For C# module and C# Azure Functions module development only) Install **[.NET Core SDK](https://www.microsoft.com/net/download)**
    - You need .NET Core SDK 2.1 or later to run it on ARM.

1. (For Python module development only): Install **[Cookiecutter](https://github.com/audreyr/cookiecutter)**

    ```
    pip install -U cookiecutter
    ```

1. (For Node.js module development only) Install **[Node.js](https://nodejs.org/en/download/)**, **[Yeoman](http://yeoman.io/)** and **[Azure IoT Edge Node.js module generator](https://github.com/Azure/generator-azure-iot-edge-module)**

    ```
    npm i -g yo generator-azure-iot-edge-module
    ```