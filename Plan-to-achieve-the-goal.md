What we have done up to now are as follows.

We are using Android Studio as the development environment. Java is the language that we are coding the app and XML is the language used for the layout files. Other than that we have used Figma an online tool to create the sketches of the user interfaces.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e3/Android_Studio_Icon_%282014-2019%29.svg/1200px-Android_Studio_Icon_%282014-2019%29.svg.png" width="100" height="100">
<img src="https://upload.wikimedia.org/wikipedia/en/thumb/3/30/Java_programming_language_logo.svg/1200px-Java_programming_language_logo.svg.png" width="100" height="100">
<img src="https://cdn.iconscout.com/icon/free/png-256/xml-file-2330558-1950399.png" width="100" height="100">


* The UI of the pages of our application is designed before implementing them on android studio.
* Using the Bluetooth API, we have created activities to access Bluetooth on the device and to list the paired and available devices.

These are the steps that we are planning to follow in order to extend our project furthur.
* Connecting two devices to carry out a simple one-to-one chat which should be done through a BluetoothSocket, which we haven't implemented yet in our code.
* We are also planning to store the chat history in a local database inside the internal memory of the device using SQLite. 

<img src="https://www.kindpng.com/picc/m/91-911582_sqlite-logo-hd-png-download.png" width="150" height="100">


* The plan for implementing group chats is to create multiple socket connections and pass the messages while keeping the group admin's device as a server to pass messages to all the other devices. But still, we have to conduct thorough research on the feasibility to implement this method without dropping the Bluetooth connection.



