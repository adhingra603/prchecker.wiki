The following aspects of the Docker image provide a good starting point for security:

- There are no exposed inbound ports: only outbound connections to Slack and GitHub are made by the worker
- The worker is not [linked] (https://docs.docker.com/engine/userguide/networking/default_network/dockerlinks/) to any other worker, or to any other container
- The worker does not have any volumes mounted from the host

