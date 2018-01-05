To connect to a device one needs to first [scan it](https://github.com/Polidea/react-native-ble-plx/wiki/Scanning).

When a `Device` is scanned it is possible to establish a connection by calling:
```
bleManager.connectToDevice(
  deviceIdentifier: DeviceId,
  options: ?ConnectionOptions,
): Promise<Device>
```
* `deviceIdentifier: DeviceId`—is obtained from `Device.id`
  * Android—it is the MAC address
  * iOS—it is an UUID
* `options: ?ConnectionOptions`—Connection specific options to be passed before connection happen.
  * `autoConnect?: boolean`—Whether to directly connect to the remote device (false) or to automatically connect as soon as the remote device becomes available (true). [Android only]
  * `requestMTU?: number`—Whether MTU size will be negotiated to this value. It is not guaranteed to get it after connection is successful.

When the connection is no longer needed one should disconnect by either calling:
```
device.cancelConnection(): Promise<Device>
```
or
```
bleManager.cancelDeviceConnection(deviceIdentifier: DeviceId): Promise<Device>
```
In both situations the returned `Promise` will be resolved with the same (closed) `Device`

Note:
* on some Android devices [connecting when a scan is running may cause problems](https://stackoverflow.com/a/47841993/6564880)