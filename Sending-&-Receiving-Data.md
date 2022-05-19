This is the key step that we hope to achieve. Now we have successfully connected Bluetooth devices, each one has a connected `BluetoothSocket`. Now we can share information between devices using the `BluetoothSocket`. Since each devices has a connected `BluetoothSocket`, Both of them can read and write data to the streams using `read(byte[])` and `write(byte[])`.

We can transfer data by using `BluetoothSocket` according to the following steps,

* Take `InputStream` and `OutputStream` to transmit data through the socket using `getInputStream()` and `getOutputStream()` method respectively.

* Then  read and write data to the streams using `read(byte[])` and `write(byte[])`.





