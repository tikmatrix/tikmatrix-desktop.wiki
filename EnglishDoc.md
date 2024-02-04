## Welcome to the tiktok-matrix Chinese documentation!

## tiktok-matrix is a **locally deployed** system that can **group control** multiple Android phones for **Tiktok automation**.

Before running the system, you should prepare the following:
## **WARNING: Please do not test it with your usual phone!!!! Because the system will regularly empty the video clips from the phone albums in order to ensure long-term stable operation!!! **
1. Windows computer at least 1 (Windows 7 or above)
2. Android phone at least 1 (support Android 4.4 - Android 11, because the cast screen using open source [minicap](https://github.com/DeviceFarmer/minicap) support limitations)
3. a USB cable to connect the phone and computer

## Computer Network Configuration

1. close the computer firewall, because the phone and computer need to transfer data to each other through the intranet ip, the firewall will block the connection by default
2. disable vpn global rules, because vpn global rules will also block connections to the 192.168 segment of the intranet.

## Connecting to a cell phone

1. Turn on the developer mode of your phone and enable USB debugging. 2.
2. Turn on USB debugging (security setting)
3. Open USB installation
4. Connect the phone to the computer via USB cable, if it is the first time to plug the phone into the computer, it will pop up a pop-up window asking whether to allow usb debugging, please click allow

## Install the package

1. Download the .msi package from [here](https://github.com/niostack/tiktok-matrix/releases). 2.
2. Double-click the package to install it

## Starting the system

1. Open the software you just installed (you need to start it with administrator privileges, which will be prompted by a popup window by default, if not, please manually right-click and select Administrator Run)
2. Click on the WebServer startup button, a cmd window will open, do not close it.
3. Click the Agent startup button, a cmd window will open, do not close it.
4. after system startup, it will initialize the phone environment automatically, it will install 2 apk software, if the phone pops up whether to allow the installation, please click allow.
<img width="800" alt="screenshot 2024-01-24 10 31 26" src="https://github.com/niostack/tiktok-matrix/assets/12130231/157113cf-ecf2-4118-8575- 1474ad22ca9e">


## Initialization

1. Click on the button to the right of the WebServer startup button to open the tiktok-matrix operation backend page.
2. Click on the Device Management menu to see if the screen of the connected cell phone is displayed.
3. If the screen is not displayed, please refresh and try again later, if you can't see the connected device for more than 1 minute, please contact us to solve the problem!
Please contact us to solve the problem. [Screenshot 2024-01-24 10 47 32](https://github.com/niostack/tiktok-matrix/assets/12130231/58a6efa3-4f2a-43b7-b379-186fba98d7de)


## Operating Instructions

### Group Management

The first step in using the system features is to create a group, in which you can configure the rules for auto-posting and auto-feeding.
1. Click the Groups menu and click the Create button to create a group.
2. Fill in an easily recognizable title for easy management.
3. If you need to let your device open tiktok automatically to brush video, please turn on the auto-feeding switch, and configure at least 1 timer time for feeding numbers, please separate multiple times with comma. The system will automatically open tiktok to browse the recommended videos randomly at the set time, and perform random interactive operations such as liking, favoriting, paying attention, etc. according to the configuration, this function helps to improve the quality of the account, and make tiktok feel that the account is more like a real person's operation.
4. If you need to let the device publish videos automatically, please turn on the auto-publishing switch and configure at least 1 timer for auto-publishing, and separate multiple timers with commas. Currently the system supports 2 types of posting tasks: self-uploaded clips and tiktok official AI clips. If you need to add a product link to the auto-posted video, please configure 1 product link, which can be obtained by copying the link from the share button in the upper right corner of the product details.
<img width="1440" alt="Screenshot 2024-01-24 10 59 14" src="https://github.com/niostack/tiktok-matrix/assets/12130231/15b166b9-20fb-4c7f-9fc6- 4bedef8dae1b">


### Account management

1. you need to have a tiktok account associated with the connected devices
2. If you don't have an account, you can click the Device Details-Autoscript-Register button, and after a moment, you will automatically register an account and save it to the account list (the registration process requires human intervention to solve the man-machine verification picture), and after the registration is completed, please go to the account list to modify the grouping of your account. 3.
3. If you already have an account, you can click the Add button in the Account menu to save the account in the system and associate a device and group to the account. After saving the account, you can login manually or click Device Details - Auto Script - Login button to login the account automatically.
<img width="1440" alt="screenshot 2024-01-24 11 15 32" src="https://github.com/niostack/tiktok-matrix/assets/12130231/740646d8-3917-4e5c-bb6e- 607bddb7985a">

### Automated scripts

#### Auto Login

This feature is used for: manually added accounts and bound devices, then clicking the login button on the device can automate the automatic login to Tiktok. Manual intervention is required to handle the human verification code.
#### Automatic Registration

This function is used for: quick registration of Tiktok account, 所用的邮箱是@niostack.com的邮箱, the email address is automatically generated randomly. Manual intervention is required to handle the captcha.

##### How to have unlimited number of email addresses for your own domain name

1. [Easily create and route email addresses using Cloudflare email routing](https://blog.cloudflare.com/zh-cn/introducing-email-routing-zh-cn/)
2. [Use Cloudflare email routing catch-all feature](https://developers.cloudflare.com/email-routing/setup/email-routing-addresses/#catch-all-address)


#### Automatically change avatar

This function is used to upload and set the avatar automatically after the registration is completed, the avatar is a beautiful girl picture built-in by the system, and we will consider opening the function of configuring the built-in avatar later.
#### Automatically set time zone

This function is used when you need to change the time zone of your cell phone after the first deployment, the system will automatically select the corresponding time zone according to the country selected by the software.
#### Automatic Account Information Collection

This function is used to collect user name, number of followers, whether the permission to bring goods is opened or not, commission income and other information and save it to the account information, the collected information can be viewed in the account list.

<img width="1440" alt="screenshot 2024-01-24 11 49 15" src="https://github.com/niostack/tiktok-matrix/assets/12130231/4cace243-ac41-4ebd-82dc- 604f28e1d363">



### Uploading footage
Now it's just one step away from auto-posting.
1. Go back to the group management, click the Upload Clip button on the top of the group you just created, and batch upload one or more clips.
2. The system will check every minute if there are enough clips to create a timed posting task.
<img width="1440" alt="Screenshot 2024-01-24 11 24 06" src="https://github.com/niostack/tiktok-matrix/assets/12130231/fd6e3715-c47f-49cf-8a64- b2d055c4b0a5">


### Auto-posting

1. After uploading the material and waiting for 1 minute, you can open the AutoPublish menu to see if the auto-publishing task is created successfully, note: now it is just a pre-created timed task, not really executing the publishing task.
2. If you don't see the publishing task, please check: whether the automatic publishing switch is turned on in the group, whether there is an account associated with the group, and whether you uploaded the material to the group.
3. When the time comes, the system will automatically turn on tiktok and push the material to the cell phone for a fully automated publishing operation. If you have configured a product link, it will be added automatically.
<img width="1431" alt="screenshot 2024-01-24 11 44 07" src="https://github.com/niostack/tiktok-matrix/assets/12130231/6820ac2b-e11a-4df2-a0be- 1b16ffb046db">



### Auto-feed
1. If the grouping is enabled and there is an account available in the grouping, the system will check and create a timer task every minute. 2.
2. You can check the status of all timed tasks in the Auto-Numbering menu.
3. The duration of each task is 10 minutes, and the task will be exited automatically when it is finished.
4. The feed will automatically refresh the recommended videos, each video will be watched for 1-30 seconds randomly, and will be liked, favorite and followed randomly.
<img width="1429" alt="Screenshot 2024-01-24 11 37 44" src="https://github.com/niostack/tiktok-matrix/assets/12130231/14ba3077-d52b-4eaa-a208- 474e3036a329">

 Translated with www.DeepL.com/Translator (free version)