To establish a connection between two devices, one device(server) should open a server socket and the other one(client) should initiate the connection using the server device's MAC address.

**Connecting as server**

* Initializing an instance of `BluetoothServerSocket` by calling the `listenUsingRfcommWithServiceRecord()` method.

* Listening for connection requests by calling `accept()`

* Release server socket by calling `close()`


**Connecting as client**

* Create an instance of `BluetoothSocket` by calling `createRfcommSocketToServiceRecord(UUID)` on `BluetoothDevice` object

* Initializing the connection by calling `connect()`

