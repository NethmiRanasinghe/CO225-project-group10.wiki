The aim of this process is to search the local area for Bluetooth-enabled devices and request some information about those devices. 

A  nearby Bluetooth device responds to a discovery request only if it is currently accepting information requests by being discoverable. 

If a device is discoverable, it responds to the discovery request by sharing some information, such as the device's name, its class, and its unique MAC address. Using this information, the device that is performing the discovery process can then choose to initiate a connection to the discovered device.


To start the discovery it is possible to use `startDiscovery()` method of `BluetoothAdapter` class.Then, the activity should register a `BroadcastReceiver` with `BluetoothDevice.ACTION_FOUND` action.
```
if (!mBluetoothAdapter.isDiscovering()) {

            //check BT permissions in manifest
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




To cancel the discovery we can use `cancelDiscovery()` method.


***


**`bluetoothDevice`**

Represents a remote Bluetooth device. Use this to request a connection with a remote device through a `BluetoothSocket` or query information about the device such as its name, address, class, and bonding state


***
