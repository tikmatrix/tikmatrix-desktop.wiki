# Welcome to tiktok-matrix Chinese usage documentation!

## tiktok-matrix is a **locally deployed** system that can **group control** multiple Android phones and perform **Tiktok automation**.

Before running the system, you should prepare the following:
## **Warning: Please do not use your usual mobile phone to test! ! ! Because in order to ensure long-term stable operation, the system will regularly clear the video material in the mobile phone album! ! ! **
1. At least 1 Windows computer (Windows 7 or above)
2. At least 1 Android phone (supports Android 4.4 - Android 11, because the open source [minicap](https://github.com/DeviceFarmer/minicap) supports limitations for screen mirroring)
3. Connect your phone and computer with a USB cable

## Computer network configuration

1. Turn off the computer firewall, because the mobile phone and the computer need to transmit data to each other through the intranet IP, and the firewall will block the connection by default.
2. Turn off VPN global rules, because VPN global rules will also block connections to the intranet 192.168 network segment.

## Connect to mobile phone

1. Turn on the developer mode of your phone and enable USB debugging
2. Turn on USB debugging (security settings)
3. Open the USB installation
4. Connect the phone to the computer through the USB data cable. If this is the first time the phone is plugged into the computer, a pop-up window will pop up asking whether USB debugging is allowed. Please click Allow.

## Install software package

1. Download the .msi installation package from [here](https://github.com/niostack/tiktok-matrix/releases)
2. Double-click the installation package to install

## Start the system

1. Open the software you just installed(It needs to be started with administrator privileges. A pop-up window will pop up by default. If not, please right-click and select Run as Administrator)
2. Select target country
3. If your network environment meets the requirements of tiktok, you need to click to disable the proxy.
4. If you need the system to manage the proxy function of your phone, please fill in a usable http proxy address.
5. Click the WebServer start button and a cmd window will open. Do not close it.
6. Click the Agent start button and a cmd window will open. Do not close it.
7. After the system starts, it will automatically initialize the mobile phone environment and install 2 apk software. If the mobile phone pops up whether to allow the installation, please click Allow.
<img width="800" alt="Screenshot 2024-01-24 10 31 26" src="https://github.com/niostack/tiktok-matrix/assets/12130231/157113cf-ecf2-4118-8575-1474ad22ca9e ">


## Initialization

1. Click the button to the right of the WebServer start button to open the tiktok-matrix operation background page
2. Click the device management menu to check whether the connected mobile phone screen is displayed.
3. If the screen is not displayed, please refresh and try again later. If you cannot see the connected device for more than 3 minutes, please contact us for resolution.
![Screenshot 2024-01-24 10 47 32](https://github.com/niostack/tiktok-matrix/assets/12130231/58a6efa3-4f2a-43b7-b379-186fba98d7de)


## Instructions

### Group management

The first step to use system functions is to create a group, in which you can configure rules for automatic publishing and automatic account maintenance.
1. Click the group menu and click the Create button to create a group
2. Fill in an easily identifiable title to facilitate subsequent management.
3. If you want the device to automatically open TikTok to watch videos, please turn on the automatic account maintenance switch and configure at least one account maintenance timer. Please separate multiple times with commas. The system will automatically open tiktok at the specified time to randomly browse recommended videos, and perform random interactive operations such as likes, favorites, and followers according to the configuration. This function helps improve the quality of the account and makes tiktok feel that the account is more like a real person. operate.
4. If you need the device to automatically publish videos, please turn on the automatic publishing switch and configure at least one automatic publishing time. Please separate multiple times with commas. Currently, the system supports two types of publishing tasks: materials uploaded by yourself and tiktok official AI materials. If you need to add a product link to the automatically posted video, please configure a product link. This link can be obtained by copying the link from the share button in the upper right corner of the product details.
<img width="1440" alt="Screenshot 2024-01-24 10 59 14" src="https://github.com/niostack/tiktok-matrix/assets/12130231/15b166b9-20fb-4c7f-9fc6-4bedef8dae1b ">


### Account Management

1. You need to associate a tiktok account with the connected device
2. If you do not have an account, you can click the device details - automatic script - registration button. After a moment, an account will be automatically registered and automatically saved to the account list (the registration process requires manual intervention to resolve the human-machine verification image). After the registration is completed Please go to the account list to modify the account grouping.
3. If you already have an account, you can click the Add button in the account menu to save the account to the system and associate a device and group with the account. After saving, you can manually log in to the account or click the Device Details-Automatic Script-Login button to automatically log in to the account.
<img width="1440" alt="Screenshot 2024-01-24 11 15 32" src="https://github.com/niostack/tiktok-matrix/assets/12130231/740646d8-3917-4e5c-bb6e-607bddb7985a ">

### Automatic script

#### auto login

This function is used for: manually adding an account and binding the device, and then clicking the login button of the device to automatically log in to Tiktok. Manual intervention is required to process the human-machine verification code.
#### Automatic registration

This function is used to quickly register a Tiktok account. The email address used is the email address of @niostack.com, and the email address is automatically and randomly generated. Manual intervention is required to process the human-machine verification code.

##### How to have an unlimited number of email addresses for your own domain name

1. [Easily create and route email addresses with Cloudflare Email Routing](https://blog.cloudflare.com/zh-cn/introducing-email-routing-zh-cn/)
2. [Use Cloudflare email routing catch-all function](https://developers.cloudflare.com/email-routing/setup/email-routing-addresses/#catch-all-address)

#### Automatically modify avatar

This function is used to automatically upload and set an avatar after registration is completed. The avatar is a beautiful girl picture built into the system. We will consider opening and configuring the built-in avatar function later.
#### Automatically set time zone

This function is used for: When you need to modify the time zone of your mobile phone after the first deployment, the system will automatically select the corresponding time zone based on the country selected by the software.
#### Automatic account information collection

This function is used to: collect the account's user name, number of fans, whether the permission to bring goods is enabled, commission income and other information and save it to the account information. The collected information can be viewed in the account list.

<img width="1440" alt="Screenshot 2024-01-24 11 49 15" src="https://github.com/niostack/tiktok-matrix/assets/12130231/4cace243-ac41-4ebd-82dc-604f28e1d363 ">



### Upload material
Now you're just one step away from automatic publishing.
1. Return to group management, click the upload material button on the group you just created, and upload one or more materials in batches
2. The system will check every minute whether there is enough material to create a scheduled release task
<img width="1440" alt="Screenshot 2024-01-24 11 24 06" src="https://github.com/niostack/tiktok-matrix/assets/12130231/fd6e3715-c47f-49cf-8a64-b2d055c4b0a5 ">


### Automatically publish

1. After uploading the material and waiting for 1 minute, you can open the automatic publishing menu to check whether the automatic publishing task is successfully created. Note: Now only the scheduled task is created in advance, and the publishing task is not actually executed.
2. If you do not see the publishing task, please check: whether the automatic publishing switch is turned on for the group, whether there is an account associated with the group, and whether materials have been uploaded to the group.
3. When the time reaches the scheduled time, the system will automatically open tiktok and automatically push the materials to the mobile phone for a fully automatic publishing operation. If a product link is configured, the product link will also be added automatically.
<img width="1431" alt="Screenshot 2024-01-24 11 44 07" src="https://github.com/niostack/tiktok-matrix/assets/12130231/6820ac2b-e11a-4df2-a0be-1b16ffb046db ">



### Automatic account maintenance
1. If the automatic account maintenance function is turned on for a group and there are accounts available in the group, the system will check and create scheduled account maintenance tasks every minute.
2. You can view the status of all scheduled account maintenance tasks in the automatic account maintenance menu
3. The duration of each account maintenance task is 10 minutes. Once the account maintenance is completed, it will automatically exit.
4. Account maintenance will automatically refresh the recommended videos. The viewing time of each video is randomly 1-30 seconds, and the like, favorite and follow operations will be performed randomly.
<img width="1429" alt="Screenshot 2024-01-24 11 37 44" src="https://github.com/niostack/tiktok-matrix/assets/12130231/14ba3077-d52b-4eaa-a208-474e3036a329 ">