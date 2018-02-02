To interact with Bluetooth characteristics (read/write/notify) one must first discover what characteristics are available (even if you know what you are connecting to and what properties it has, the BLE stack underneath does not). To do so one must call:

    device.discoverAllServicesAndCharacteristics(): Promise<Device>
or

    bleManager.discoverAllServicesAndCharacteristicsForDevice(
      deviceIdentifier: DeviceId,
    ): Promise<Device>
In both situations the promise will resolve after all services and characteristics are discovered.

Note:
* We are aware that vanilla iOS API makes it possible to discover services/characteristics in a more granular way. Unfortunately—for now the library is trying to find a least common denominator for all supported OSes and Android allows only to discover everything at once
* On some older Android devices there is a known bug. The service discovery is resolved with an empty array of services without any error. What usually helps is to disconnect/powercycle bluetooth adapter. We do not have a pair of device/peripheral that would reliably show this behaviour to workaround it—if someone would be able to reproduce this feel free to open an issue and help us fix it.