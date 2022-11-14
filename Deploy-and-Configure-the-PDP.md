* ⏬ [Getting Started](Home)
* ▶️ [Deploy and Configure the Policy Decision Point (this page)](Deploy-And-Configure-the-PDP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Policy Management](Policy-Management)
* ⏬ [Policy Language](Policy-Language)
* ⏬ [Terms and Conditions API](Terms-and-Conditions-API)
* ⏬ [Policy Checks](Policy-Checks)
* ⏬ [Policy Decision Endpoint API](Policy-Decision-Point-API)

In order to initialize a local PDP instance, it will be necessary to:
* Pre-configure the PDP
* Build the PDP Docker Image
* Select a method for the deployment

## Configuration


The PDP gets all its configuration (if the env variables are not used) from the file located under `config/config.json`.
The parameters that are accepted, and their meaning, are as follows:

- **auth_server_url**: complete url (with "https") of the Authorization server.
- **prefix**: "/path"-formatted string to indicate where the reverse proxy should listen. The proxy will catch any request that starts with that path. Default is "/pdp"
- **host**: Host for the proxy to listen on. For example, "0.0.0.0" will listen on all interfaces
- **port**: Port for the proxy to listen on. By default, **5567**. Keep in mind you will have to edit the docker file and/or kubernetes yaml file in order for all the prot forwarding to work.
- **check_ssl_certs**: Toggle on/off (bool) to check certificates in all requests. This should be forced to True in a production environment
- **debug_mode**: Toggle on/off (bool) a debug mode of Flask. In a production environment, this should be false.
- **client_id**: string indicating a client_id for an already registered and configured client. **This parameter is optional**. When not supplied, the PEP will generate a new client for itself and store it in this key inside the JSON.
- **client_secret**: string indicating the client secret for the client_id. **This parameter is optional**. When not supplied, the PEP will generate a new client for itself and store it in this key inside the JSON.

## Deployment using Docker
### Usage & functionality

For simplicity, docker is the best approach to run. First build the image (make sure you are in the folder where Dockerfile is):

```sh
docker build -t um-pdp-engine .
```

Then simply run:
```sh
docker run -p 5566:5566 -d um-pdp-engine
```

If by any reason you are unable to bind port 5566, you can use a different one:

```sh
docker run -p <desired-port>:5566 -d um-pdp-engine
```

As the pdp engine runs aside with a MongoDB service as sidecar in a kubernetes context, a service of the database has to be up before the pdp launches. For that you can run the following command:

```sh
sudo docker run -p 27017:27017 -d mongo
```

If this is running in a development environment without proper DNS setup, add the following to your docker run command:
```sh
--add-host <auth-server-dns>:<your-ip>
```

Where **configured-port** is the port configured inside the config.json file inside the image. The default image is called **eoepca/um-pdp-engine:latest**. In addition to this, it is possible to override configuration parameters through Docker Environment variables.

If this is running in a development environment without proper DNS setup, add the following to your docker run command:
```sh
--add-host <auth-server-dns>:<your-ip>
```

## Deployment using Helm Charts

### Pre-requisites

Installed Helm v2 ([Official installation guide](https://v2.helm.sh/docs/using_helm/))

Installed Minikube (Can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca))

### Configuration

The global values used in the definition of the charts can be modified in the [values.yaml](https://github.com/EOEPCA/um-pdp-engine/blob/develop/charts/pdp-engine/values.yaml) of the chart definition.

### Installation

In order to deploy this repository with Helm Charts is needed to navigate to the ```/charts``` path within the repo.
Run the following command specifying the name of the release:

```sudo helm install --name myRelease ./pdp-engine/```


> ⏭️ Next step: [Chart Configuration](Chart-Configuration)