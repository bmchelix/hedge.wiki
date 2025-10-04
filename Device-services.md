A device service is a software module for interacting with and managing a specific type or group of devices in the IoT environment. Device services abstract the complexities of device communication, ensuring a standardized and seamless integration of diverse devices into the hEdge IoT Platform environment.

Managing device services is an essential aspect of EdgeX Foundry. It provides a centralized mechanism for handling interactions between devices and the environment. Device services also establish communication between microservices and the physical devices in the IoT ecosystem. These services make sure integration, data flow, and control over the connected devices. 

## Using open-source device services
Open-source device services are developed and provided as part of the open-source EdgeX environment. These services are freely available, modifiable, and distributable under an open-source license, allowing developers and organizations to leverage, customize, and contribute to them. Open-source device services enable interoperability and flexibility in the EdgeX ecosystem.

### To use a device service
1. Select the appropriate open-source device service based on your device type to use these services.
2. Navigate to the user documentation for the available open-source device services.
3. Follow the instructions to integrate the selected open-source device service into your deployment.
This step involves configuring the service with device-specific details, such as communication protocols, data formats, and connection settings. 
4. Install the new device service.
This step ensures seamless communication between your devices and the environment.
5. Verify the integration by checking device readings, commands, and interactions through the hEdge IoT Platform user interface.

## Developing a device service
Developing a custom device service is essential in specific scenarios where the existing open-source device services might not fully meet the specific requirements of a particular device or IoT ecosystem.

### To develop a device service
1. Refer to the user documentation for guidance about developing custom device services.
2. Understand the EdgeX device service architecture, interfaces, and coding conventions outlined in the documentation.
3. Use the SDKs, libraries, and sample code to encourage the development of your custom device service; customize the service logic to handle device-specific functionalities, data formats, and communication protocols.
4. Test your custom device service in a controlled environment to make sure it communicates with your devices and adheres to standards.
5. Package your custom device service for deployment in the hEdge IoT Platform environment.
The device service must connect to the device instance to collect the data. The connectivity details depend on the protocol to enable the device UI to support protocol-specific inputs.
6. Add the following configuration to the device service:
<img width="1416" height="153" alt="image" src="https://github.com/user-attachments/assets/a3cb8239-3604-4620-82da-f0654f4a24be" />
Example:
<img width="1405" height="154" alt="image" src="https://github.com/user-attachments/assets/314c1d41-2455-4b2f-b9a0-49e7e402f3da" />
7. Update the device service source code to read the above configuration.  

## Installing the new device service
The installation process for a device service using the hEdge IoT Platform Software Development Kit (SDK) involves several steps for seamless integration and operation in the hEdge IoT Platform ecosystem.

### Before you begin
1. Make sure that you have a hEdge IoT Platform instance. 
2. Gather necessary information about the device service, including communication protocols, device-specific parameters, and any required configurations.

### To install a new device service
1. Use the hEdge IoT Platform SDK to build a device service container image customized to the specific requirements of the device.
2. Modify the Docker Compose file (**docker-compose-node.yaml**) to include the service definition for the newly built device service.
3. Add essential configuration parameters, entry points, volumes, and startup commands to the service definition in the Docker Compose file.
Adhere to a consistent naming convention by prefixing the service, container, and host names with device-. For example: device-rest
4. Append the service name and associated IP address (127.0.0.1) to the /etc/hosts file on the node machine.
This step ensures proper name resolution.
5. Start the service by executing the following command:
***
make run env=node <service name>
***
This command starts and operationalizes the device service in the hEdge IoT Platform environment.

### Sample Docker Compose entry
This sample Docker Compose entry showcases the configuration for a device service named device-xyz, including command parameters, environment variables, network settings, and volume mappings.
***
yaml
device-xyz:
  command: /device-xyz -cp=consul.http://${CURRENT_HEDGE_NODE_SERVER_NAME}:8500 --registry --confdir=/res
  container_name: device-xyz
  entrypoint:
    - /tmp/hedge-scripts/hedge_device_service_wait_install.sh
  environment:
    <<: *x-edgex-env-variables
    SERVICE_HOST: device-xyz
  hostname: device-xyz
  image:attach:internal:IT-Operations-Management.Operations-Management.HelixedgeGithubdev.Using.Device-management.Device-services.Installing-the-new-device-service.WebHome@filename ${REGISTRY}hedge-device-xyz:${DOCKER_TAG:-latest}
  networks:
    - edgex-network
  ports:
    - "127.0.0.1:<service port>:<service port>"
  read_only: true
  restart: always
  security_opt:
    - no-new-privileges:true
  user: 2002:2001
  volumes:
    - edgex-init:/edgex-init:ro,z
    - hedge-scripts:/tmp/hedge-scripts:ro,z
    - /tmp/edgex/secrets/device-xyz:/tmp/edgex/secrets/device-xyz:ro,z

***




