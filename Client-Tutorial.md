CupCake Client is the GUI application that allows you to run and manage CupCake bots running both on your machine and also remotely.

## Creating a new connection
First, make sure you have at least one CupCake account added. Press the **New Connection** button and wait for the **New Connection** window to appear. Chose the Profile (settings scheme), Account, and input the World ID, then press the **Create** button. A new tab containing the connection Log will be opened informing you of the progress. By typing in the input box at the bottom of the window, you can execute commands.
Connections can be closed from **Connection -> Close Connection** or by simply closing the tab.

## Attaching to an external Server
CupCake also allows you to control CupCake instances running on other machines using its Attach feature. By clicking on **Attach...** You will be prompted to enter the IP address of the server and its password. Once connected, you will be able to use all the functions like you would normally do. The only difference is that when closing the CupCake window this time, only your connection will be terminated, and the CupCake bot will still keep running on the target machine.

## Settings
This section will explain the settings that can be changed in CupCake.

### Accounts
To manage your Accounts, navigate to **Tools -> Manage Accounts...** A new window will open which will show you the saved Accounts. To create a new account, click on **New**. This will open up the **New Account** window which has a few fields that you can fill. The Name field is only for displaying purposes and must not match with the actual username of the player. CupCake uses Rabbit and supports many different account types.   

#### Regular accounts 
For regular accounts (i.e. accounts created on EverybodyEdits.com) both Email and Password fields must be filled. CupCake encrypts passwords to make them harder for hackers to steal.

#### Facebook
Facebook accounts only require the Token field. The password can be left empty. 

To generate a Facebook AccessToken:  
- Visit Graph API Explorer
- Click on the button "Get Access Token", then click on the blue button that says the same.
- Copy the Access Token from the textbox. It should be after "Access Token: ".
- You can't use this AccessToken every time. It will expire after 1 or 2 hour(s). 

***

#### Other account types
Take a look at the wiki page for Rabbit: [https://github.com/Decagon/Rabbit/wiki#explanation-of-parameters](https://github.com/Decagon/Rabbit/wiki#explanation-of-parameters) 

### Profiles
Profiles specify the configuration to be used when joining a room. To manage your Profiles, navigate to **Tools -> Manage Profiles...** A new window will open which will show you the saved Profiles. When you first open CupCake, a new Profile named "\<Default\>" is created for you. To create a new profile, click on **New**. This will open up the **New Profile** window which has a few fields that you can fill. The Name field is only for displaying purposes.

#### Profile Folders
Each profile has its own folder. Every .dll file placed in this folder will be loaded and scanned for CupCake plugins. To install plugins for a specific profile configuration, you can put them in this folder.

#### Profile Databases
Each profile also requires a Database. Their usage will be explained in a later part of this guide.

***

### Databases
Databases are used to retain data and plugin configuration. To manage your Databases, navigate to **Tools -> Manage Databases...** A new window will open which will show you the saved Databases. When you first open CupCake, a new Database named "\<Default\>" is created for you. To create a new database, click on **New**. This will open up the **New Local Database** window which has a few fields that you can fill. The Name field is only for displaying purposes.

#### Local Databases
Local databases are stored in files with .db extensions. SQLite is used for this purpose.

#### Other types of Databases
To add a new database which is not stored locally, Right-click on **New** button and select **Advanced...**. This will bring up the **New Database** window. Here you can select your database Engine and enter a Connection String.

##### None (Engine)
This basically means that no database will be used and instead, all data will be stored in RAM. All data stored in this type of database will be lost once the bot is shut down. Connection String will be ignored here.

##### MySQL
MySQL can be used for connecting to remote servers, used when sharing a database between multiple people.  
[Help for Connection Strings](https://www.connectionstrings.com/mysql/)

##### SQLite
SQLite is usually used for accessing local databases.  
[Help for Connection Strings](https://www.connectionstrings.com/sqlite/)

## Installing Plugins
To add a plugin, navigate to **Tools -> Open Profiles Folder...** This will open a new window where you can see folders named after your profiles. Select the right folder and paste the files in that folder.  
If you want to install a Plugin for all Profiles, you can copy it to `My Documents\CupCake\Plugins\`

## Recent list
If there is a configuration that you use very often, you can rename it from the recent list by Right-clicking on the item and select **Rename...**  
To remove an item from this list, select **Remove From List**