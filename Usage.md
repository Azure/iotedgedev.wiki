Here's how you create a solution, build and deploy modules, and then setup and start the Edge runtime. 

### Step 1: Create Azure IoT Edge Solution

The following command will setup the folder structure required for this module

> Replace `edgesolution1` with the name of your solution.  Use `.` to create in the current folder.

```
iotedgedev solution edgesolution1
cd edgesolution1
```

#### Folder Structure

When you create a new solution, it will have the following contents:

1. **modules folders** - Contains all of the modules for your IoT Edge Solution.
    - The iotedgedev module assumes that you'll structure your Dockerfiles exactly like the filtermodule sample.  Have a Docker folder in the root of the solution, then subfolders within that to support multiple Docker files.
        
    > It is important that you follow this structure or the module will not work.  Please make suggestions or fork this solution if you would like a different behavior.

1. **.env** - Contains all the required Environment Variables for your IoT Edge Solution.

1. **.gitignore** - A .gitignore file for your IoT Edge Solution.

1. **Configuration File Templates** - There are two files in the root of the solution:

    - `deployment.template.json` - Contains the config that is deployed to your IoT Edge device. It contains references to your modules, module routes and desired property information.
    - `runtime.template.json` - Contains the config used by your IoT Edge runtime.  It contains your device connection string, your container registry settings and is used when you call the `iotedgedev setup` or `iotedgedev start` commands.

1. **config folder** - All expanded config files are copied to this folder and these files are used at runtime.

1. **logs folder** - Contains all the Docker log files for the Runtime and your modules.

### Step 2: Update Environment Variables

The settings used for this module are stored in a .env file in the root of your solution. System or User Environment Variables take precedence over values in .env file.

1. Open `.env` and set variables

    You only need to set the `IOTHUB_CONNECTION_STRING` AND `DEVICE_CONNNECTION_STRING` settings, which you can get from the Azure Portal.

    ```
    IOTHUB_CONNECTION_STRING=""
    DEVICE_CONNECTION_STRING=""
    ```

    > You can use the `DOTENV_FILE` Environment Variable to point to a different .env file, such as .env.integration or .env.test. This is helpful in CI/CD pipeline scenarios where you'll want to target different environments and devices to ensure all scenarios are tested.

    IoT Edge Dev Tool offers a wizard-like command to guide you through setting up Azure and also setting up the Environment Variables properly.

    ```
    iotedgedev azure
    ```

### Step 3: Build and Deploy Modules

> Use `sudo` for Linux.  You __will not__ be able to build on the Raspberry Pi, because the .NET Core SDK does not support ARM. You can build on an x86 based machine and deploy to Pi.

```
iotedgedev build --deploy
```

The- `build` command will build each module in the `modules` folder and push it to your container registry.  The- `--deploy` command will apply the generated `config/deployment.json` configuration file to your IoT Edge device.  You could also call `deploy` directly with `iotedgedev deploy`.

You can configure what modules will be built and deployed by using the `ACTIVE_MODULES` env var in the `.env` file. You can configure which Dockerfiles get built and deployed by using the `ACTIVE_DOCKER_DIRS` env var.

### Step 4: Setup and Start the IoT Edge Runtime

> Use 'sudo' for Linux/RaspberryPi

```
iotedgedev start
```

The `start` command will apply the `/config/runtime.json` file to your IoT Edge device and will start the IoT Edge runtime. You can also call `iotedgedev setup` and `iotedgedev start` independently.
   
### Step 5: Monitor Messages

```
iotedgedev monitor
```

This will print messages sent from the device specified in DEVICE_CONNECTION_STRING. To use this command, you first need to install the [iothub-explorer](https://github.com/Azure/iothub-explorer) npm package with the following command:

```bash
npm i -g iothub-explorer
```

> NOTE: iothub-explorer is included in the [IoT Edge Dev Container](dev-machine-setup/#iot-edge-dev-container)

### Step 6: Create a new Module

After you have everything running from the IoT Edge Tool solution template, the next step is to develop all the custom modules you need for your scenario.  Here's how you do that:

1. Install the .NET Core Module Template

    This is the same template I used to create the filtermodule.  It includes a sample C# module project and Docker files.

    ```bash
    dotnet new -i Microsoft.Azure.IoT.Edge.Module
    ```

1. Create a new Module

    From the root of your solution:

    ```bash
    dotnet new  aziotedgemodule -o modules/mymodule
    ```

    Now, when you run `iotedgedev build` you will see that `mymodule` is also built and pushed to your container registry.

1. Add Message Property

    We are going to add a new custom property to the message as it is flowing through the system so we can see that our module is working.

    1. Open `/modules/mymodule/Program.cs`.
    1. Add the following line right above the `SendEventAsync` call.

    ```csharp
    pipeMessage.Properties.Add("abc", "123");
    await deviceClient.SendEventAsync("output1", pipeMessage);
    ```
    
1. Add Module to Config

    1. Open `deployment.template.json`. 
    1. Copy and paste the filtermodule section and change filtermodule to mymodule.

    ```javascript
        "mymodule": {
            "version": "1.0",
            "type": "docker",
            "status": "running",
            "restartPolicy": "always",
            "settings": {
                "image": "${CONTAINER_REGISTRY_SERVER}/mymodule:0.0.1-amd64",
                "createOptions": ""
            }
        }
    ```
    > Make sure you change it in two places, the name and the `settings.image` property.

1. Add Route to Config

    By default, your new module acts as a simple pass through. It receives messages and passes them to the output. We will add `mymodule` in between our existing `sensor` and `filter` modules. 

    1. Open `deployment.template.json`
    1. Replace `$edgeHub.properties.desired.routes` with the following:

    ```javascript
        "routes": {
          "sensorToMyModule": "FROM /messages/modules/temp-sensor-module/outputs/temperatureOutput INTO BrokeredEndpoint(\"/modules/mymodule/inputs/input1\")",
          "myModuleToFilter": "FROM /messages/modules/mymodule/outputs/output1 INTO BrokeredEndpoint(\"/modules/filtermodule/inputs/input1\")",
          "filterToIoTHub": "FROM /messages/modules/filtermodule/outputs/output1 INTO $upstream"
        },
    ```

1. Build and Deploy Modules

    Now that we have the module created, code added, and config updated, we are going to rebuild, deploy our module.

    > You will notice that the IoT Edge Runtime automatically detects a new deployment, retrieves the new module, applies the new route and keeps sending messages.

    `iotedgedev build --deploy`

1. Monitor Messages

    Now when we view the messages flowing through the system, we'll see an additional 'abc' property:

    ```bash
    iotedgedev monitor
    ```

    ```javascript
        "machine": {
            "temperature": 102.97201423520322,
            "pressure": 10.338583900213024
        },
        "ambient": {
            "temperature": 20.577302686906094,
            "humidity": 26
        },
        "timeCreated": "2017-12-31T15:15:13.8580843Z"
        }
        ---- application properties ----
        {
            "abc": "123",
            "MessageType": "Alert"
        }
    ```

That's all there is to it.  You can now get started implementing your IoT Edge scenario!