The first step is adding the Bluetooth permissions to the manifest file in order to use the relevant APIs.

Then, Bluetooth setup is accomplished in two steps using the `BluetoothAdapter`


***


**`BluetoothAdapter`**


This respresent the local Bluetooth adapter.The `BluetoothAdapter` is the entry point for all Bluetooth interaction. Using this, we can discover other Bluetooth devices, query a list of paired devices, instantiate a `BluetoothDevice` using a known MAC address, and create a `BluetoothServerSocket` to listen for communications from other devices.

***
1. Make the `BluetoothAdapter` object

  ``BluetoothAdapter mBluetoothAdapter;

    mBluetoothAdapter = BluetoothAdapter.getDefaultAdapter();

   The `BluetoothAdapter` is required for all Bluetooth activity. Bluetooth adapter object is initialized using `getDefaultAdapter()`.


2. Enable Bluetooth

   There can be three possible scenarios
   * If the bluetooth adapter is null.That means the device can't use bluetooth,
     it can be notified through logs.
     

   * If the bluetooth isn't enabled, it is going to enable by clicking on the button.

   * If the bluetooth is already enabled, it can be disabled by clicking on the button.

   Basically, by clicking on the button, we can switch between ON & OFF states. 

 

