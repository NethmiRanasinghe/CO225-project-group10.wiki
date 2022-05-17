The first step is adding the Bluetooth permissions to the manifest file in order to use the relevant APIs.

Then, Bluetooth setup is accomplished in two steps using the `BluetoothAdapter`

`BluetoothAdapter`
***


The `BluetoothAdapter` is the entry-point for all Bluetooth interaction. Using this, you can discover other Bluetooth devices, query a list of  paired devices, instantiate a `BluetoothDevice` using a known MAC address, and create a `BluetoothServerSocket` to listen for communications from other devices.