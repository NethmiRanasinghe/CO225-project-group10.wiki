 
First, create an intent filter that catches the bond state change when pairing occurs. Then another register is registered

```
IntentFilter filter = new IntentFilter(BluetoothDevice.ACTION_BOND_STATE_CHANGED);
registerReceiver(mBroadcastReceiver4, filter);
```

Code snippet for `BroadcastReceiver`,

```
private final BroadcastReceiver mBroadcastReceiver4 = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            final String action = intent.getAction();

            if (action.equals(BluetoothDevice.ACTION_BOND_STATE_CHANGED)) {
                BluetoothDevice mDevice = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
                //3 cases:
                //case1: bonded already
                if (mDevice.getBondState() == BluetoothDevice.BOND_BONDED) {
                    Log.d(TAG, "BroadcastReceiver: BOND_BONDED.");
                    mBTDevice = mDevice;
                }
                //case2: creating a bone
                if (mDevice.getBondState() == BluetoothDevice.BOND_BONDING) {
                    Log.d(TAG, "BroadcastReceiver: BOND_BONDING.");
                }
                //case3: breaking a bond
                if (mDevice.getBondState() == BluetoothDevice.BOND_NONE) {
                    Log.d(TAG, "BroadcastReceiver: BOND_NONE.");
                }
            }
        }
    };
```
In the above code, there are three cases,
* The First case detects a device that is already bonded.
* The second case creates a bond.
* The third case is broken a bond.

Here, we implement `AdapterView.OnItemClickListener`interface. This is an interface definition for a callback to be invoked when an item in this `AdapterView` has been clicked.

Android `BluetoothDevice` `createBond()` Start the bonding (pairing) process with the remote device.

![](https://www.seekpng.com/png/detail/265-2656682_phone-connection-vector-connect-mobile-icon-png.png)

 





