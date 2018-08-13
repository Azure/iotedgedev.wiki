Here's how you create a solution, build and deploy modules, and then setup and start the Edge runtime. 

### Step 1: Create Azure IoT Edge Solution

The following command will setup the folder structure required for this module

> Replace `edgesolution1` with the name of your solution.  Use `.` to create in the current folder.

```
iotedgedev create edgesolution1
cd edgesolution1
```

#### Folder Structure

When you create a new solution, it will have the following contents:

1. **`modules` folder** - Contains all of the modules for your IoT Edge Solution.
    > It is important that you follow this structure or the module will not work.  Please make suggestions or fork this solution if you would like a different behavior.

1. **.env** - Contains all the required Environment Variables for your IoT Edge Solution.

1. **.gitignore** - A .gitignore file for your IoT Edge Solution.

1. **Configuration File Templates** - There are two files in the root of the solution:

    - `deployment.template.json` - Contains the config that is deployed to your IoT Edge device. It contains references to your modules, module routes and desired property information.

1. **`config` folder** - All expanded config files are copied to this folder and these files are used at runtime.

1. **`logs` folder** - Contains all the Docker log files for the Runtime and your modules.

### Step 2: Update Environment Variables

The settings used for this module are stored in a .env file in the root of your solution. System or User Environment Variables take precedence over values in .env file.

1. Open `.env` and set variables

    You only need to set the `IOTHUB_CONNECTION_STRING` AND `DEVICE_CONNECTION_STRING` settings, which you can get from the Azure Portal.

    ```
    IOTHUB_CONNECTION_STRING=""
    DEVICE_CONNECTION_STRING=""
    ```

    > You can use the `DOTENV_FILE` Environment Variable to point to a different .env file, such as .env.integration or .env.test. This is helpful in CI/CD pipeline scenarios where you'll want to target different environments and devices to ensure all scenarios are tested.

    IoT Edge Dev Tool offers a wizard-like command to guide you through setting up Azure and also setting up the Environment Variables properly.

    ```
    iotedgedev iothub setup
    ```

### Step 3: Build and Deploy Modules

```
iotedgedev build --deploy
```

The- `build` command will build each module in the `modules` folder and push it to your container registry.  The- `--deploy` command will apply the generated `config/deployment.json` configuration file to your IoT Edge device.  You could also call `deploy` directly with `iotedgedev deploy`.

You can configure what modules will be built and deployed by using the deployment manifest template (deployment.template.json file in the solution root folder by default) and the `BYPASS_MODULES` environment variable in the `.env` file. You can configure which Dockerfiles get built and deployed by using the `ACTIVE_DOCKER_PLATFORMS` environment variable.

### Step 4: Setup and Start the IoT Edge Runtime

- [Linux X64](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-linux)
- [Linux ARM32](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-linux-arm)
- [Windows with Windows container](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-windows-with-windows)
- [Windows with Linux container](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-windows-with-linux)
- [IoT Core](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-core)
   
### Step 5: Monitor Messages

```
iotedgedev monitor
```

This will print messages sent from the device specified in `DEVICE_CONNECTION_STRING`. To use this command, you first need to install [Azure CLI 2.0](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest) and [Azure CLI IoT Extension](https://github.com/Azure/azure-iot-cli-extension/) (for Python 3.5+), or [iothub-explorer](https://github.com/Azure/iothub-explorer) (for other Python versions) NPM package with the following command:

```bash
npm i -g iothub-explorer
```

> NOTE: Azure CI 2.0, Azure CLI IoT Extension, and iothub-explorer is included in the [IoT Edge Dev Container](dev-machine-setup/#iot-edge-dev-container)

### Step 6: Create a new Module

By default, IoT Edge Dev Tool will add a C# module named `filtermodule` when you create the solution (this behavior can be changed with the `--module/-m` and `--template/-t` options of the `iotedgedev create` command). After you have everything running from the IoT Edge Tool solution template, you may want to add new modules to the solution. Here's how you do that:

1. Install the module scaffolding tools and templates
    1. For C# modules and C# Functions modules, install [.NET Core SDK](https://www.microsoft.com/net/download).
        - You need .NET Core SDK 2.1 or later to run it on ARM.
        - C# modules and C# Functions modules scaffolding is based on the [dotnet new template engine](https://docs.microsoft.com/en-us/dotnet/core/tools/custom-templates) coming with the .NET Core SDK. IoT Edge Dev Tool will install the templates automatically.
    1. For Python modules, install **[Cookiecutter](https://github.com/audreyr/cookiecutter): `pip install -U cookiecutter`
        - IoT Edge Dev Tool will install the Python module templates automatically.
    1. For Node.js modules, install [Yeoman](http://yeoman.io/) and [Azure IoT Edge Node.js module generator](https://github.com/Azure/generator-azure-iot-edge-module): `npm i -g yo generator-azure-iot-edge-module`

1. Add a new module

    From the root of your solution:

    ```bash
    iotedgedev add mymodule --template csharp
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
    
1. Check deployment manifest template

    1. Open `deployment.template.json`. 
    2. You can see that `filtermodule` and `mymodule` are already added in the `modules` section.

1. Update the routes

    When adding a new module, IoT Edge Dev Tool will add a default `mymoduleToIoTHub` route (an extra `sensorToMymodule` for the default module added when creating the solution).

    Let's make your new module act as a simple pass through. We will add `mymodule` in between our existing `sensor` and `filter` modules. 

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