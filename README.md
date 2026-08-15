# Three Tier Architecture Deployment on AWS EKS

Stan's Robot Shop is a sample microservice application you can use as a sandbox to test and learn containerised application orchestration and monitoring techniques. It is not intended to be a comprehensive reference example of how to write a microservices application, although you will better understand some of those concepts by playing with Stan's Robot Shop.


This sample microservice application has been built using these technologies:
- NodeJS
- Java
- Python
- Golang
- PHP
- MongoDB
- Redis
- MySQL
- RabbitMQ
- Nginx
- AngularJS

## Build from Source
This is the environment before starting the build.

```shell
export INSTANA_AGENT_KEY="<your agent key>"
```

Now build all the images.

```shell
docker-compose build
```

Modified the `.env` file and changed the image registry, we need to push the images to that registry

```shell
docker-compose push
```

## Run Locally
We can run it locally for testing.

If we did not build from source, don't worry all the images are on Docker Hub. We can Just pull down those images first using:

```shell
docker-compose pull
```

Fire up Stan's Robot Shop with:

```shell
docker-compose up
```

Fire up some load as well:

```shell
docker-compose -f docker-compose.yaml -f docker-compose-load.yaml up
```

There is also only limited support on ARM architectures at the moment.

## Marathon / DCOS

## Kubernetes
We can run Kubernetes locally using minikubeor on one of the many cloud providers.

The Docker container images are all available on Docker Hub

Install Stan's Robot Shop to Kubernetes cluster using the Helm chart.

To deploy the Instana agent to Kubernetes, just use the helm chart.

## Accessing the Store
If we are running the store locally via *docker-compose up* then, the store front is available on localhost port 8080

If we are running the store on Kubernetes via minikube then, find the IP address of Minikube and the Node Port of the web service.

```shell
$ minikube ip
$ kubectl get svc web
```

If we are using a cloud Kubernetes / Openshift / Mesosphere then it will be available on the load balancer of that system.

## Load Generation
A separate load generation utility is provided in the `load-gen` directory. This is not automatically run when the application is started. The load generator is built with Python and Locust. The `build.sh` script builds the Docker image, optionally taking *push* as the first argument to also push the image to the registry. The registry and tag settings are loaded from the `.env` file in the parent directory. The script `load-gen.sh` runs the image, it takes a number of command line arguments. You could run the container inside an orchestration system (K8s) as well if you want to, an example descriptor is provided in K8s directory. For End-user Monitoring ,load is not automatically generated but by navigating through the Robotshop from the browser .

## Website Monitoring / End-User Monitoring

### Docker Compose

To enable Website Monioring / End-User Monitoring (EUM) see the official documentation for how to create a configuration. There is no need to inject the JavaScript fragment into the page, this will be handled automatically. Just make a note of the unique key and set the environment variable `INSTANA_EUM_KEY` and `INSTANA_EUM_REPORTING_URL` for the web image within `docker-compose.yaml`.

### Kubernetes

The Helm chart for installing Stan's Robot Shop supports setting the key and endpoint url required for website monitoring.
