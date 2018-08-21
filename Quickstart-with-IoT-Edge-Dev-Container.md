Here is the absolute fastest way to get IoT Edge Dev Tool (aka `iotedgedev`) running on your dev machine with the IoT Edge Dev Container.

If you are using a separate Edge device, like a Raspberry Pi, you do not need to run all of these steps on your IoT Edge device, you can install and setup Edge runtime directly on the device. See the [Edge Device Setup](edge-device-setup) wiki page for more information on setting up your Edge device.

> Note: See the ["Test Coverage"](test-coverage) wiki page to see what the IoT Edge Dev Tool has been tested with.

You can use the IoT Edge Dev Tool container to avoid having to install all the dependencies on your local dev machine. The only thing you need to install is Docker. All of the other dev dependencies are included in the container. 

1. **Install [Docker](https://docs.docker.com/engine/installation/)**

    - Open Docker Settings and setup a Shared Drive that you'll use to store your IoT Edge Solution files.

1. **Run the IoT Edge Dev Container**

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

1. **Initialize IoT Edge solution and setup Azure resources**

    `iotedgedev init`

    > `iotedgedev init` will run both `iotedgedev new .` and `iotedgedev iothub setup`, which will create a new solution and setup your Azure resources in a single command.

1. **Add modules to IoT Edge solution**

    > `iotedgedev new .` will add a default C# `filtermodule` to the solution. You can add more modules with: `iotedgedev add modulename --template csharp`
    
    > Currently the available template values are `csharp`, `nodejs`, `python`, `csharpfunction`. We are working on supporting more templates.

1. **Build IoT Edge modules**

    `iotedgedev build`
 
1. **Setup the IoT Edge Simulator**

    `iotedgedev setup`

1. **Start the IoT Edge Simulator to run the solution**

    `iotedgedev start`
    > You can also combine setup and start with `iotedgedev start --setup`

1. **Monitor messages sent from IoT Edge Simulator to IoT Hub**

    `iotedgedev monitor`

1. **Stop the IoT Edge Simulator**

    `iotedgedev stop`

1. **Push IoT Edge modules**

    `iotedgedev push`

1. **Deploy modules to IoT Edge device**

    `iotedgedev deploy`
    > You can also combine push and deploy with `iotedgedev push --deploy`

1. **Monitor Messages sent from IoT Edge Runtime to IoT Hub**

    `iotedgedev monitor`