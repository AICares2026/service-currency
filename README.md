# Currency Service

The Currency Service does the conversion from one currency to another.
It is a C++ based service.

## Building the Docker image

To build the currency service image, run the following from the root directory:

```sh
make build
```

This wraps `docker build -t <ECR_BASE>/currency:<IMAGE_TAG> .`.
Override `IMAGE_TAG` or `ECR_REGISTRY` via environment variables as needed.

## Deploying the service

The service is deployed to Kubernetes (EKS) via Helm. Authenticate, then deploy:

```sh
make push-deploy
```

This builds and pushes the image to ECR, then installs/upgrades the Helm chart.
See the `Makefile` for individual targets (`build`, `push`, `deploy`, `undeploy`, `status`).
