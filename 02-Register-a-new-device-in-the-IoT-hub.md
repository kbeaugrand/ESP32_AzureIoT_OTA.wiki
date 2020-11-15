# Register a new device in the IoT hub

In this section, you create a device identity in the identity registry in your IoT hub. A device cannot connect to a hub unless it has an entry in the identity registry. For more information, see the [IoT Hub developer guide](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-identity-registry#identity-registry-operations).

1. In your IoT hub navigation menu, open **IoT Devices**, then select **New** to add a device in your IoT hub.

    ![Create device identity in portal](https://github.com/MicrosoftDocs/azure-docs/blob/master/includes/media/iot-hub-include-create-device/create-identity-portal-vs2019.png?raw=true)

1. In **Create a device**, provide a name for your new device, such as **myDeviceId**, and select **Save**. This action creates a device identity for your IoT hub.

   ![Add a new device](https://github.com/MicrosoftDocs/azure-docs/blob/master/includes/media/iot-hub-include-create-device/create-a-device-vs2019.png?raw=true)

> [!IMPORTANT]
> Because the IoT hub will be publicly discoverable as a DNS endpoint, be sure to avoid entering any sensitive or personally identifiable information when you name it.

1. After the device is created, open the device from the list in the **IoT devices** pane. Copy the **Primary Connection String** to use later.

    ![Device connection string](https://github.com/MicrosoftDocs/azure-docs/blob/master/includes/media/iot-hub-include-create-device/device-details-vs2019.png?raw=true)

> [!NOTE]
> The IoT Hub identity registry only stores device identities to enable secure access to the IoT hub. It stores device IDs and keys to use as security credentials, and an enabled/disabled flag that you can use to disable access for an individual device. If your application needs to store other device-specific metadata, it should use an application-specific store. For more information, see [IoT Hub developer guide](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-identity-registry).