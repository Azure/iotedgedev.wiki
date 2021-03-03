# Using IoTEdgeDev to Build Deployments

Once you have finished adding all of your modules, you can build your deployment and test using the simulator.

## Build your solution (deployment)

```bash
Usage: iotedgedev build [OPTIONS]

  Build the solution

Options:
  -p, --push           Push module images to container registry  [default:
                       False]
  -d, --deploy         Deploy modules to Edge device using deployment.json in
                       the config folder  [default: False]
  -f, --file TEXT      Specify the deployment manifest template file
                       [default: deployment.template.json]
  -P, --platform TEXT  Specify the platform  [default: amd64]
  -h, --help           Show this message and exit.
```

## Test using the simulator
```bash
Usage: iotedgedev start [OPTIONS]

  Start IoT Edge simulator. To start in solution mode, use `iotedgdev
  simulator start -s [-v] [-b]`. To start in single module mode, use
  `iotedgedev simulator start -i input1,input2 [-p 53000]`

Options:
  -u, --setup          Setup IoT Edge simulator before starting.  [default:
                       False]
  -s, --solution       Start IoT Edge simulator in solution mode using the
                       deployment.json in config folder.  [default: False]
  -v, --verbose        Show the solution container logs.  [default: False]
  -b, --build          Build the solution before starting IoT Edge simulator
                       in solution mode.  [default: False]
  -f, --file TEXT      Specify the deployment manifest file. When `--build`
                       flag is set, specify a deployment manifest template and
                       it will be built.  [default:
                       config\deployment.amd64.json]
  -P, --platform TEXT  Specify the platform  [default: amd64]
  -i, --inputs TEXT    Start IoT Edge simulator in single module mode using
                       the specified comma-separated inputs of the target
                       module, e.g., `input1,input2`.
  -p, --port INTEGER   Port of the service for sending message.  [default:
                       53000]
  -h, --help           Show this message and exit.
```

## Deploying your solution (deployment)

After you've built your solution, you can deploy it to the target device you selected in the `iotedgedev init` phase. You can use the following command to deploy to your target device.

```bash
Usage: iotedgedev deploy [OPTIONS]

  Deploy solution to IoT Edge device

Options:
  -f, --file TEXT  Specify the deployment manifest file  [default:
                   config\deployment.amd64.json]
  -h, --help       Show this message and exit.
```

## Updating your solution (deployment)

Any time you would like to update your solution (deployment) on your target device, you can do so by re-deploying your solution. 
Note: Your device will have to kill the IoT Edge Runtime and restart. If you would like to update your device's twin properties or target conditions, you must follow [this guide](https://docs.microsoft.com/en-us/cli/azure/ext/azure-iot/iot/edge/deployment?view=azure-cli-latest#ext_azure_iot_az_iot_edge_deployment_update) and do so via the [Azure Cli](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli).

Note: IoTEdgeDev is meant to develop deployments for individual devices. There is currently no support for scaled deployments on this tool. However, this feature is in the development team's backlog.

## F.A.Q.

Q: Does IoTEdgeDev support Layered Deployments?
A: We plan on adding support for layered deployments soon. However, in the meantime you take any one of these steps to create and deploy layered deployments.

### Before you create your layered deployment, push the module images you created in IoTEdgeDev to a container registry.
#### First, set up your container registry

You can also use IoT Edge Dev Tool to host the IoT Edge runtime from your own Azure Container Registry or a local container registry. Set the `.env` values for your container registry and run the following command. It will pull all the IoT Edge containers from Microsoft Container Registry, tag them and push them to the container registry you have specified in `.env`. 

Create an Azure Container Registry through [the portal](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal) or the [Azure CLI](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli). Go to your container registry in the Azure portal and click on the "Access Keys" page on the left sidebar. Toggle the enable Admin feature, and then copy the following information to your .env file in your working directory for your current IoTEdgeDev solution.

```
CONTAINER_REGISTRY_SERVER="<login_server"
CONTAINER_REGISTRY_USERNAME="<admin_user>"
CONTAINER_REGISTRY_PASSWORD="<password>"
``` 

#### Now you can push your module images to your container registry

> Use 'sudo' for Linux/Raspberry Pi

```bash
iotedgedev docker setup
```

If you would like to update or add module images after you have already run the above, run the following command:

```bash
iotedgedev push
```

### 1. Follow [this guide](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-deploy-at-scale?view=iotedge-2018-06) to create a layered deployment from the modules you created in IoTEdgeDev. 

### 2. Follow [this guide](https://docs.microsoft.com/en-us/cli/azure/ext/azure-iot/iot/edge/deployment?view=azure-cli-latest#ext_azure_iot_az_iot_edge_deployment_create) to create a deployment using the Azure Cli. You can install the Azure Cli [here](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli).

Note: The `--content` field is to be filled with your deployment manifest. You can generate your deployment manifest in iotedgedev and then change it to meet the layered deployments format as laid out in [this guide](https://docs.microsoft.com/en-us/azure/iot-edge/module-deployment-monitoring?view=iotedge-2018-06#layered-deployment). You can point to the URIs of the modules you just pushed in your deployment manifest.

