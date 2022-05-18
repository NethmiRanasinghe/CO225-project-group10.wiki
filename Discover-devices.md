The aim of this process is to search the local area for Bluetooth-enabled devices and request some information about those devices. 

A  nearby Bluetooth device responds to a discovery request only if it is currently accepting information requests by being discoverable. 

If a device is discoverable, it responds to the discovery request by sharing some information, such as the device's name, its class, and its unique MAC address. Using this information, the device that is performing the discovery process can then choose to initiate a connection to the discovered device.


To start the discovery it is possible to use `startDiscovery()` method of `BluetoothAdapter` class.Then, the activity should register a `BroadcastReceiver` with `BluetoothDevice.ACTION_FOUND` action.
```
if (!mBluetoothAdapter.isDiscovering()) {

            //checking the bluetooth permissions given in the manifest file
            checkBTPermissions();

            mBluetoothAdapter.startDiscovery();
            IntentFilter discoverDevicesIntent = new IntentFilter(BluetoothDevice.ACTION_FOUND);
            registerReceiver(mBroadcastReceiver3, discoverDevicesIntent);
 }
```
A sample code snippet for `BroadcastReceiver`

```
private BroadcastReceiver mBroadcastReceiver3 = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            final String action = intent.getAction();
            Log.d(TAG, "onReceive: ACTION FOUND.");

            if (action.equals(BluetoothDevice.ACTION_FOUND)) {
                BluetoothDevice device = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
                mBTDevices.add(device);
                Log.d(TAG, "onReceive: " + device.getName() + ": " + device.getAddress());
                mDeviceListAdapter = new DeviceListAdapter(context, R.layout.device_adapter_view, mBTDevices);
                lvNewDevices.setAdapter(mDeviceListAdapter);
            }
        }
};
```
After completing discovery, system will broadcast `BluetoothDevice.ACTION_FOUND` `Intent`.This `Intent` contains extra fields `EXTRA_DEVICES` and `EXTRA_CLASS`, representing a `BluetoothDevice` and a `BluetoothClass` respectively.

Here, we are using `ArrayList` to hold devices we are searching for.

If we are using any android version greater than `LOLLIPOP`, it is necessary to require a special permission check to start discovery.

To cancel the discovery we can use `cancelDiscovery()` method.


***


**`bluetoothDevice`**

Represents a remote Bluetooth device. Use this to request a connection with a remote device through a `BluetoothSocket` or query information about the device such as its name, address, class, and bonding state


***
