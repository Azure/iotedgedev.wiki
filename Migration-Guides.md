IoT Edge Dev Tool 1.0.0 provides support for the GA release of Azure IoT Edge and other new features, while on the other hand, introduces some breaking changes to better serve these new features.

### Updated command list and options
During the public preview, there are three CLI styles in iotedgedev:
* **iotedgedev *verb* --*parameter***, for example, `iotedgedev monitor --timeout 100`
* **iotedgedev *noun* --*verb* --*parameter***, for example, `iotedgedev modules --add filtermodule --template csharp`
* **iotedgedev --*verb***, for example, `iotedgedev --set-config`

The problems with these 3 styles are:
* They are just inconsistent.
* For the second style, users would see the verb shown together with the parameter in help messages, for example:
![image](https://user-images.githubusercontent.com/716650/43530980-6097bb68-95e1-11e8-96f6-15db9cf8d1dc.png)
This is little bit confusing since the verb (`add`, `build`, `push`, `deploy`) should be at the same level as the command (`modules`) instead of the parameters (`template`, `no-build`). In addition, most of the parameters only work with specific verb. For example, the `--template` parameter only works when `--add` is specified. If more operations are added to a command in the future, users would see more irrelevant parameters.

Inspired by the scheme of Docker CLI, IoT Edge Dev Tool 1.0.0 comes with a a new CLI UX. All commands are organized into five categories: `docker`, `iothub`, `runtime`, `simulator`, and `solution`. The general style is **iotedgedev _category_ _command_ --_parameter_**. For some frequently used commands, there is also an **iotedgedev _command_ --_parameter_** style shortcut (only if the shortcut won't cause confusion, similar to the relationship between `docker logs` and `docker container logs`). The shortcuts also add backward compatibility with some current style commands.

Here is what you would see when you type `iotedgedev --help` (shortcuts are intentionally listed before the categories):
![image](https://user-images.githubusercontent.com/716650/43531276-05dddee0-95e2-11e8-924c-2d267fa48e4d.png)

Here is the help message for a category:
![image](https://user-images.githubusercontent.com/716650/43531829-4639af04-95e3-11e8-9d7b-a89cbcf14151.png)

Here is the help message for a specific command. Only the parameters relevant to the command is listed. I also add parameter shortcuts, like `-t` below for `--template`, whenever possible.
![image](https://user-images.githubusercontent.com/716650/43531411-47f65186-95e2-11e8-9961-ed8d2c9fd32e.png)

Below is a full table of the public preview commands, new commands, and shortcut (if any):


Current | New | Shortcut
-- | -- | --
--set-config | solution genconfig |  
solution --create --module --template | solution new --module --template | new
init | solution init | init
e2e | solution e2e | e2e
addmodule --template | solution add --template | add --template
build --push --deploy | solution build --push --deploy | build --push --deploy
push --deploy --no-build | solution push --deploy --no-build | push --deploy --no-build
deploy | solution deploy | deploy
setup | runtime setup |  
start | runtime start |  
restart | runtime restart |  
stop | runtime stop |  
status | runtime status |  
monitor --timeout | iothub monitor --timeout | monitor --timeout
azure --setup --credentials --service-principal --subscription --resource-group-location --resource-group-name --iothub-sku --iothub-name --edge-device-id --update-dotenv | iothub setup --credentials --service-principal --subscription --resource-group-location --resource-group-name --iothub-sku --iothub-name --edge-device-id --update-dotenv |  
modules --add --template | solution add --template | add --template
modules --build | solution build | build
modules --push | solution push | push
modules --deploy | solution deploy | deploy
runtime --setup | runtime setup |  
runtime --start | runtime start |  
runtime --stop | runtime stop |  
runtime --restart | runtime restart |  
runtime --status | runtime status |  
docker --setup-registry | docker setup-registry |  
docker --clean --remove-modules --remove-containers --remove-images | docker clean --remove-modules --remove-containers |  
docker --logs --show-logs --save-logs | docker logs --show-logs --save-logs |  
  | simulator setup |  
  | simulator stop |  
  | simulator start --single |  
  | simulator stop |  
  | simulator modulecred |  

### Building image in containers by default
The recent releases of IoT Edge module templates ship with Dockerfiles which will build the code binaries in the containers. For example, C# module developers now don't need to run `dotnet build` or `dotnet publish` on their development machine, and a single `docker build` command will build the binaries in the container and copy them to the final module image. As a result, the `iotedgedev build` will only build the Dockerfiles, but not the module code. You can check the Dockerfile scaffolded with the modules to learn how to migrate to container building.

### Deprecation of `ACTIVE_MODULES`
With the full support of deployment manifest template for module management, IoT Edge Dev Tool 1.0.0 now comes with new logic of determining modules Dockerfile to build. The `ACTIVE_MODULES` environment variable will be replaced by the image placeholders (whose format looks like `${MODULES.filtermodule.amd64}`) in deployment manifest, and the `BYPASS_MODULES` and `ACTIVE_DOCKER_PLATFORMS` environment variables jointly. IoT Edge Dev Tool will built a Dockerfile if it meets either of the following two requirements:
1. The module name is not in `BYPASS_MODULES`, and a module specifies `${MODULES.modulename.platform}` as its image in the deployment manifest template.
1. The module name is not in `BYPASS_MODULES`, and the platform is in `ACTIVE_DOCKER_PLATFORMS`.

The default value of `BYPASS_MODULES` and `ACTIVE_DOCKER_PLATFORM` are both `""`, which means you only need to update the deployment manifest template to specify which Dockerfiles to build. Although this will serve most requirements, you are free to update `BYPASS_MODULES` and `ACTIVE_DOCKER_PLATFORM` for your specific scenarios.

### Retiring `iotedgectl`
With the GA release of Azure IoT Edge, iotedgectl (a.k.a, [azure-iot-edge-runtime-ctl](https://pypi.org/project/azure-iot-edge-runtime-ctl/)) is retired. In IoT Edge Dev Tool 1.0.0, we replace `iotedgectl` with the IoT Edge Simulator provided by the [iotedgehubdev CLI](https://pypi.org/project/iotedgehubdev/). The `setup`, `start`, and `stop` commands will now control IoT Edge Simulator instead.

### Misc
