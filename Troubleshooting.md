- [What's my DGLux Server build (version)?](#whats-my-dglux-server-build-version)
- [How can I access the server's log file?](#how-can-i-access-the-servers-log-file)
  * [Using DGLux designer](#using-dglux-designer)
  * [Using file system](#using-file-system)
- [What's my DSLink version?](#whats-my-dslink-version)
- [How can I access dslink's log file?](#how-can-i-access-dslinks-log-file)
  * [Using DGLux designer](#using-dglux-designer-1)
  * [Using file system](#using-file-system-1)
- [How do I restart a dslink?](#how-do-i-restart-a-dslink)
- [How do I clear dslink duplicates running in the background?](#how-do-i-clear-dslink-duplicates-running-in-the-background)

## What's my DGLux Server build (version)?
1. Open **Data** tab.
1. Left-click **sys** -> **Metrics** panel -> **Server Build**

<img src="https://raw.githubusercontent.com/IOT-DSA/docs/master/images/server_build.png" width="200" alt="Server Build">

## How can I access the server's log file?
### Using DGLux designer
1. Open **Data** tab.
1. Right-click **sys** -> **Server Log** -> **Get**
1. Enter 500 and then **Invoke**.
1. Expand the text window.
1. Copy log records and save them as a text file.

<img src="https://raw.githubusercontent.com/IOT-DSA/docs/master/images/server%20log.png" width="500" alt="Server Log">

### Using file system
1. Open the DGLux server directory.
1. Go to **logs**
1. Download **dglux_server.log**.

## What's my DSLink version?
1. Open **Data** tab.
1. Expand **sys** -> **links**
1. Left-click on dslink name.
1. In the **Metrics** panel search for version.

<img src="https://raw.githubusercontent.com/IOT-DSA/docs/master/images/dslink_version.png" width="250" alt="Server Build">

## How can I access dslink's log file?
### Using DGLux designer
1. Open **Data** tab.
1. Expand **sys** -> **links**.
1. Right-click on the dslink name -> **Log** -> **Get**
1. Enter 500 and then **Invoke**.
1. Expand the text window.
1. Copy log records and save them as a text file.

<img src="https://github.com/IOT-DSA/docs/raw/master/images/dslink%20log.png" width="500" alt="DSLink Log">

### Using file system
1. Open the DGLux server directory.
1. Go to **logs**
1. Download **\<dslink name\>.log**.

## How do I restart a dslink?
1. Open DGLux UI and switch to **Data** tab.
1. Expand **sys** -> **links**.
1. Right-click on the dslink name -> **Stop Link** 
    1. <img src="https://github.com/IOT-DSA/docs/raw/master/images/dslink_stop_link.png" width="300" alt="Stop DSLink">
1. Make sure the dslink state says **stopped**.
    1. <img src="https://github.com/IOT-DSA/docs/raw/master/images/dslink_state_stopped.png" width="300" alt="DSLink Stopped">
1. Then start dslink with right-click on the dslink name -> **Start Link**
1. DSLink should change state to **connected**. If the state says **started**, dslink is not able to connect to the broker and won't be available under the **/downstream**.

## How do I clear dslink duplicates running in the background?
1. Stop dslink with right-click on the dslink name -> **Stop Link**.
1. Connect to the server using **ssh** client (Putty, iTerm, ssh). 
1. In the command line interface type `ps aux | grep dart`. This should display a list of all the Dart dslinks and their corresponding process IDs. If you're looking for a Java dslink use `ps aux | grep java`.
    1. <img src="https://github.com/IOT-DSA/docs/raw/master/images/ssh_ps_aux.png" width="1000" alt="PS AUX">
1. If you see a process with the same name as the dslink you just stopped, then it's a copy of dslink running in the background. There shouldn't be any duplicates by default, but this could happen after the broker restarted incorrectly.
1. Kill the duplicate process using its process ID `kill 1754`. There might be more than one duplicate, feel free to add multiple IDs separated with space.
1. Start dslink with right-click on the dslink name -> **Start Link** in the DGLux UI.