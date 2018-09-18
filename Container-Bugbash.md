Here is the absolute fastest way to get IoT Edge Dev Tool (aka `iotedgedev`) running on your dev machine with the IoT Edge Dev Container.

You can use the IoT Edge Dev Tool container to avoid having to install all the dependencies on your local dev machine. The only thing you need to install is Docker. All of the other dev dependencies are included in the container. 

1. **Install [Docker CE](https://docs.docker.com/install/)**

    - Open Docker Settings and setup a Shared Drive that you'll use to store your IoT Edge solution files.
    - On Windows, currently only Linux mode is supported.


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
    sudo docker run -ti -v /var/run/docker.sock:/var/run/docker.sock -v /home/iotedge:/home/iotedge microsoft/iotedgedev
    ```

1. **Initialize IoT Edge solution and setup Azure resources**

    `iotedgedev init`

    > `iotedgedev init` will create a solution and setup your Azure IoT Hub in a single command. The solution comes with a default C# module named `filtermodule`.

    Open .env file, update the `CONTAINER_REGISTRY_SERVER`, `CONTAINER_REGISTRY_USERNAME` and `CONTAINER_REGISTRY_PASSWORD` correspondingly.

    <details>
    <summary>Expected results</summary>

    1. You should see structure of current folder like below:

    ```
        │  .env
        │  .gitignore
        │  deployment.template.json
        │
        ├─.vscode
        │      launch.json
        │
        └─modules
            └─filtermodule
                │  .gitignore
                │  Dockerfile.amd64
                │  Dockerfile.amd64.debug
                │  Dockerfile.arm32v7
                │  Dockerfile.windows-amd64
                │  filtermodule.csproj
                │  module.json
                │  Program.cs
    ```

    2. Open `.env` file, you should see the `IOTHUB_CONNECTION_STRING` and `DEVICE_CONNECTION_STRING` environment variables filled correctly.
    3. Open `deployment.template.json` file   
        1. You should see below section in the modules section:

        ```
        "filtermodule": {
            "version": "1.0",
            "type": "docker",
            "status": "running",
            "restartPolicy": "always",
            "settings": {
                "image": "${MODULES.filtermodule.amd64}",
                "createOptions": ""
            }
        }
        ```

        2. Two default routes are added:
        
        ```
        "routes": {
            "sensorTofiltermodule": "FROM /messages/modules/tempSensor/outputs/temperatureOutput INTO BrokeredEndpoint(\"/modules/filtermodule/inputs/input1\")",
            "filtermoduleToIoTHub": "FROM /messages/modules/filtermodule/outputs/* INTO $upstream"
        }
        ```

    4. You should see privacy statement like below:

        ```
        Welcome to iotedgedev!
        -------------------------
        Telemetry
        ---------
        The iotedgedev collects usage data in order to improve your experience.
        The data is anonymous and does not include commandline argument values.
        The data is collected by Microsoft.
        
        You can change your telemetry settings by updating 'collect_telemetry' to 'no' in ~/.iotedgedev/setting.ini
        ```

    5. Open `~/iotedgedev/setting.ini` file in the container, you should see below content:
        
        ```
        [DEFAULT]
        firsttime = no
        collect_telemetry = yes
        ```

    </details>

1. **Add modules to IoT Edge solution**

    `iotedgedev add <module-name> --template <template>`
    
    > Currently the available template values are `csharp`, `nodejs`, `python`, `csharpfunction`. We are working on supporting more templates.

    <details>
    <summary>Expected results</summary>

	1. You should see an "ADD COMPLETE" message at the end of the terminal output
    
    2. You should see module files added to the modules folder
	
    3. You should see a new section for your newly added module in `deployment.template.json` file's modules section
    
    4. You should see a new route from your newly added module to upstream

    </details>

    <details>
    <summary>Tip</summary>

    Add as many modules and as diverse as you like, and update the module code and routes correspondingly. For example, you can make the modules to filter temp sensor messages sequentially and send to upstream.

    </details>

1. **Build IoT Edge module images**

    `sudo iotedgedev build`

    <details>
    <summary>Expected results</summary>

    1. You should see a "BUILD COMPLETE" for each module and no error messages in the terminal output.
	2. Open `config/deployment.json` file, you should see the module image placeholders expanded correctly.
    3. Run `sudo docker image ls`, you should see the module images you just built.

    </details>

1. **Setup and start the IoT Edge Simulator to run the solution**

    `sudo iotedgedev start --setup`

    > IoT Edge Simulator does not support running Python and C modules yet. You'll need IoT Edge Runtime to run your Python and C modules.

    <details>
    <summary>Expected results</summary>

    1. You should see an "IoT Edge Simulator has been started in solution mode." message at the end of the terminal output
    2. Run `sudo docker ps`, you should see your modules running as well as an edgeHubDev container

    </details>

1. **Monitor messages sent from IoT Edge Simulator to IoT Hub**

    `iotedgedev monitor`

    <details>
    <summary>Expected results</summary>

    1. You should see your expected messages sending to IoT Hub

    </details>

1. **Stop the IoT Edge Simulator**

    Press Ctrl-C to stop the monitor session, and run `sudo iotedgedev stop`

    <details>
    <summary>Expected results</summary>

	1. You should see an "IoT Edge Simulator has been stopped successfully." message at the end of the terminal output
    2. Run `sudo docker ps`, you should not see your modules nor the edgeHubDev container running.
    
    </details>

1. **Push IoT Edge module images**

    `sudo iotedgedev push`

    <details>
    <summary>Expected results</summary>

    1. You should see a "PUSH COMPLETE" message for each module and no error messages in the terminal output.
    
    </details>

1. **Deploy modules to IoT Edge device**

    `iotedgedev deploy`
    > You can also combine push and deploy with `iotedgedev push --deploy`

    <details>
    <summary>Expected results</summary>

    1. You should see a "DEPLOYMENT COMPLETE" message at the end of the terminal output.
    
    </details>
