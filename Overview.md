The **Azure IoT Edge Dev Tool** enables you to do all of the following with simple one-line CLI commands.

1. **Start Container**: 

    `docker run -it -v /var/run/docker.sock:/var/run/docker.sock -v c:/temp/iotedge:/home/iotedge microsoft/iotedgedev`

    This container includes all of the dependencies you need for IoT Edge development, including:

    - Docker
    - .NET Core SDK
    - Python
    - Pip
    - Azure CLI

    You can also directly install with: `pip install iotedgedev`   
    
1. **Create Solution**: Create a new IoT Edge Solution that includes a sample module and all the the required configuration files.

    `iotedgedev solution edgesolution1`

    `cd edgesolution1`

1. **Setup Azure**: Creates or selects your Azure IoT Hub and Edge Device and updates your Environment Variables.

    `iotedgedev azure`

    > This must be run from the root of your solution, so make sure you cd into the `edgesolution1` folder before you run this command.

1. **Build, Push & Deploy**: Build, Push and Deploy modules: 

    `iotedgedev push --deploy`
    
    > This will `dotnet build`, `publish`, `docker build, tag and push` and `deploy modules` to your IoT Edge device.

    If your module is not dotnet, then the dotnet build/publish steps will be skipped.
    
1. **Setup & Start**: Setup and Start the IoT Edge Runtime: 

    `iotedgedev start`

1. **View Messages**: View Messages Sent from IoT Edge to IoT Hub: 

    `iotedgedev monitor`

1. **View Logs**: View and Save Docker log files: 

    `iotedgedev docker --logs`

1. **Setup Custom Registry**: Use a Custom Container Registry: 

    `iotedgedev docker --setup-registry`

Please see [Azure IoT Edge Dev Resources](https://github.com/jonbgallant/azure-iot-edge-dev) for links to official docs and other IoT Edge dev information.