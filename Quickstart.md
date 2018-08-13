Here is the absolute fastest way to get started with IoT Edge Dev. This quickstart will run a container, create a solution, setup Azure resources, build the module images, setup and start the Edge simulator, monitor messages flowing into IoT Hub and then deploy the solution to your IoT Edge devices.

Here's a 3 minute video walk-through of this Quickstart:

[![Azure IoT Edge Dev Tool: Quickstart](https://github.com/Azure/iotedgedev/blob/master/assets/edgedevtoolquickstartsmall.png)](https://aka.ms/iotedgedevquickstart)

The only thing you need to install is Docker. All of the other dev dependencies are included in the container. 

1. **Install [Docker](https://docs.docker.com/engine/installation/)**

    - Open Docker Settings and setup a Shared Drive that you'll use to store your IoT Edge Solution files.

1. **Run the Azure IoT Edge Dev Container**

    Before you run the container, you will need to create a local folder to store your IoT Edge solution files.
    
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

1. **Initialize IoT Edge Solution and Setup Azure Resources**

    `iotedgedev init`

    > `iotedgedev init` will run both `iotedgedev create .` and `iotedgedev iothub setup`, which will create a solution and setup your Azure resources in a single command.

1. **Add modules to IoT Edge Solution**

    > `iotedgedev create .` will add a default C# `filtermodule` to the solution. You can add more modules with:

    `iotedgedev add modulename --template csharp`
    
    > Currently the available template values are `csharp`, `nodejs`, `python`, `csharpfunction`. We are working on supporting more templates.

1. **Build IoT Edge Modules**

    `iotedgedev build`
 
1. **Setup the IoT Edge Simulator**

    `iotedgedev setup`

1. **Start the IoT Edge Simulator to run the solution**

    `iotedgedev start`

1. **Monitor Messages sent from IoT Edge to IoT Hub**

    `iotedgedev monitor`

1. **Push IoT Edge Modules**

    `iotedgedev push`

1. **Deploy Modules to IoT Edge Device**

    `iotedgedev deploy`
    > You can also combine push and deploy with `iotedgedev push --deploy`