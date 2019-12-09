# Running Docker images containing Software AG products with persistent volumes

You can use persistent volumes using an external storage device when running Docker images to prevent data loss caused by a container restart. Depending on your environment, to configure persistent volumes, use one of the following:

- For **Docker environments** use the `-v` option
- For **environments set in Docker Compose** use the `volumes` section
- For **environments set in Kubernetes** use a `PersistentVolume`

When running Docker images containing Software AG products, you can use persistent volumes with the following limitation: the volumes should be owned by the operating system (OS) user `sagadmin`, which has a user ID 1724 and group ID 1724. The limitation exists because currently all Software AG products are running with this user. The following sections describe how to configure persistent volumes for the correct user when running images containing Software AG products depending on your environment.

## Docker environment

In a Docker environment you can configure the ownership of a volume by using the **bind mount** or the **named volume** approach. For more information, see https://docs.docker.com/storage/volumes/.

### Using bind mount

Using bind mount means that when starting the Docker container you mount a folder that already exists on the host OS to a specific folder in the container. You might need to change the ownership of the folder before you start the container.

To set the persistent volume folder ownership and start the Docker container using bind mount:

1. Change the ownership of the folder where your external storage device is located, `my_persistent_volume`, with user ID and group ID `1724:1724` by running:

```bash
# chown 1724:1724 /home/user/my_persistent_volume
```

>Important: You can only run the `chown` command with user `root`. You can mount the local folder in the smallest or any Linux container and run the command in that container. For example by running:

```bash
$ docker run -v /home/user/my_persistent_volume:/mnt/my-persistent-volume busybox chown 1724:1724 /mnt/my_persistent_volume
```

To verify the folder ownership run:

```bash
$ ls -ld /home/user/my_persistent_volume
```

You should see `1724 1724` in the command output.

>Note: If you host has a user with ID 1724, you will see the name of that user in the output. You can ignore that, since the users on the host do not affect the ownership of the folder.

2. Start the container and mount the persistent volume folder by running:

```bash
$ docker run -d -v /home/user/my_persistent_volume/:/opt/softwareag/SoftwareAG_product/instances/default/db store/softwareag/SoftwareAG_product:product_version
```

You require the volume names for the container you are using. For more information, see:
https://github.com/SoftwareAG/sagdevops-templates/tree/master/containers.

You can now use the container for running Software AG products with persistent volumes.

### Using named volumes

Using named volumes means that when starting the Docker container, Docker automatically creates a folder and mounts it to a folder in the container.

To set the persistent volume folder ownership and start the Docker container using a named volume:

1. Create a folder for external storage named `my_persistent_volume` by running:

```bash
$ docker volume create my_persistent_volume
```

2. Change the ownership of the folder where your external storage device is located, `my_persistent_volume`, with user ID and group ID `1724:1724` by running:

```bash
$ docker run -v my_persistent_volume:/mnt/my_persistent_volume busybox chown 1724:1724 /mnt/my_persistent_volume
```

3. Start the container and mount the persistent volume folder by running:

```bash
$ docker run -d -v my_persistent_volume:/opt/softwareag/SoftwareAG_product/instances/default/db store/softwareag/SoftwareAG_product:product_version
```

You require the volume names for the container you are using. For more information, see:
https://github.com/SoftwareAG/sagdevops-templates/tree/master/containers.

You can now use the container for running Software AG products with persistent volumes.

## Docker Compose environment

When setting an environment using a Compose file, you can use an init service that changes the ownership of your main service.

>Important: You can only use the init service to change the ownership of a service under user `root`.

When creating a Compose file to change the ownership of the main service in your environment, you require the volume names for the container you are using. For more information, see:
https://github.com/SoftwareAG/sagdevops-templates/tree/master/containers.

The following example sets the volume ownership to user:group `1724:1724` for the main service named `integration-server`, where the init service that changes the volume ownership is named `integration-server-init`:

```bash
###############################################################################

#  Copyright 2013 - 2019 Software AG, Darmstadt, Germany and/or its licensors
#
#   SPDX-License-Identifier: Apache-2.0
#
#     Licensed under the Apache License, Version 2.0 (the "License");
#     you may not use this file except in compliance with the License.
#     You may obtain a copy of the License at
#
#        http://www.apache.org/licenses/LICENSE-2.0
#
#     Unless required by applicable law or agreed to in writing, software
#     distributed under the License is distributed on an "AS IS" BASIS,
#     WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
#     See the License for the specific language governing permissions and
#     limitations under the License.                                                            
#
###############################################################################

version: "3.0"
services:
  integration-server:
    image: ${REG:-softwareag}/integration-server:$TAG # target image
    ports:
      - 5555                            # container specific ports
    hostname: integration-server
    environment:
      - CC_AUTO_REGISTER               # No auto register as we don't have a server
    volumes:
      - my_persistent_volume:/opt/softwareag/IntegrationServer/instances/default/db
    depends_on:
      - integration-server-init
  integration-server-init:
    image: busybox
    volumes:
      - my_persistent_volume:/mnt/my_persistent_volume
    command: chown 1724:1724 /mnt/my_persistent_volume
volumes:
  my_persistent_volume:
```

>Note: According to the Docker compose documentation, the main service does not wait for the init service to finish. While this should not be an issue, since the init service changes the volume ownership within a few seconds, you can add a  `sleep` command to wait a while or implement logic to verify that the ownership is updated before the entrypoint of the main service, for more information see [https://docs.docker.com/compose/compose-file/#depends_on](https://docs.docker.com/compose/compose-file/#depends_on)

## Kubernetes environment

When setting an environment using Kubernetes, you can use an init container to change the ownership of your main container. For more information, see  https://kubernetes.io/docs/concepts/workloads/pods/init-containers/.

When using an init container to change the ownership of a container in your environment, you require the volume names for the container you are using. For more information, see:
https://github.com/SoftwareAG/sagdevops-templates/tree/master/containers.

For example, to set the ownership of an Integration Server container with name `is01` to user:group `1724:1724` using an `initContainer`:

```bash
###############################################################################
#  Copyright 2013 - 2019 Software AG, Darmstadt, Germany and/or its licensors
#
#   SPDX-License-Identifier: Apache-2.0
#
#     Licensed under the Apache License, Version 2.0 (the "License");
#     you may not use this file except in compliance with the License.
#     You may obtain a copy of the License at
#
#        http://www.apache.org/licenses/LICENSE-2.0
#
#     Unless required by applicable law or agreed to in writing, software
#     distributed under the License is distributed on an "AS IS" BASIS,
#     WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
#     See the License for the specific language governing permissions and
#     limitations under the License.                                                            
#
###############################################################################

apiVersion: apps/v1
kind: Deployment
metadata:
  name: is-deployment
  namespace: um-is-namespace
spec:
  selector:
    matchLabels:
      app: is
  replicas: 1
  template:
    metadata:
      labels:
        app: is
    spec:
      containers:
      - name: is01
        image:  ${store}/integration-server:${tag}
        ports:
        - containerPort: 5555
        - containerPort: 8092
        volumeMounts:
        - name: my_persistent_volume
          mountPath: /opt/softwareag/IntegrationServer/instances/default/db
      initContainers:
      - name: init-ownership
        image: busybox
        volumeMounts:
        - name: my_persistent_volume
          mountPath: /mnt/my_persistent_volume
        command: ["/bin/chown","1724:1724","/mnt/my_persistent_volume"]
      volumes:
      - name: my_persistent_volume
        emptyDir: {}
         
```

>Note: Kubernetes waits until the init container updates the volume ownership successfully before starting the main container.

