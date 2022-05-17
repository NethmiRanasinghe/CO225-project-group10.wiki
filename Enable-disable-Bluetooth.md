The first step is adding the Bluetooth permissions to the manifest file in order to use the relevant APIs.

Then, Bluetooth setup is accomplished in two steps using the `BluetoothAdapter`


***


**`BluetoothAdapter`**


This respresent the local Bluetooth adapter.The `BluetoothAdapter` is the entry point for all Bluetooth interaction. Using this, we can discover other Bluetooth devices, query a list of paired devices, instantiate a `BluetoothDevice` using a known MAC address, and create a `BluetoothServerSocket` to listen for communications from other devices.

***
* **_First step_ : Make the `BluetoothAdapter` object**

   The `BluetoothAdapter` is required for all Bluetooth activity. Bluetooth adapter object is initialized using `getDefaultAdapter()`.
   ```
   BluetoothAdapter mBluetoothAdapter;

   mBluetoothAdapter = BluetoothAdapter.getDefaultAdapter();
   ```

   

* **_Second step_ : Enable Bluetooth**

   There can be three possible scenarios
   * If the bluetooth adapter is null.That means the device can't use bluetooth, 
     it can be notified through logs.
     ```
     if(mBluetoothAdapter == null){
            Log.d(TAG, "enableDisableBT: Does not have bluetooth capability");
     }
     ```

   * If the bluetooth isn't enabled, it is going to enable by clicking on the button.
     ```
     if(!mBluetoothAdapter.isEnabled()){
            //if the bluetooth is not enabled we are using intent to turn on the bluetooth
            Intent enableBTIntent =  new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
            startActivity(enableBTIntent);

            //Intent filter is used to catch the state change
            IntentFilter BTIntent = new IntentFilter(BluetoothAdapter.ACTION_STATE_CHANGED);
            registerReceiver(mBroadcastReceiver1, BTIntent);
     }
     ```
     

   * If the bluetooth is already enabled, it can be disabled by clicking on the button.
     ```
     if(mBluetoothAdapter.isEnabled()){
            mBluetoothAdapter.disable(); //turning off the bluetooth if bt is turned on

            IntentFilter BTIntent = new IntentFilter(BluetoothAdapter.ACTION_STATE_CHANGED);
            registerReceiver(mBroadcastReceiver1, BTIntent);
     }
     ```

   Basically, by clicking on the button, we can switch between ON & OFF states. 

 

