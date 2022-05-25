## User set up guideline

To be able to run the application and operate in a virtual environment you need SMCE and Android Studio. 
So to get started you need to :

## Download
- [Android studio](https://developer.android.com/studio?gclid=EAIaIQobChMI0eewkYHs8AIVgd-yCh2wugJREAAYASAAEgKKkvD_BwE&gclsrc=aw.ds)
- [SMCE](https://github.com/ItJustWorksTM/smce-gd/releases)

### Install
To install, you need to follow these guidelines based on your operating system:
- [Install Android studio](https://developer.android.com/studio/install) 
- [Install SMCE](https://github.com/ItJustWorksTM/smce-gd)
### Install dependencies
To download the project, you need to follow this [guideline](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) **or** follow these steps:
### Step 1 
Go to our [group 12 ](https://github.com/DIT113-V22/group-12) repository 

**Choice 1:** Download the zip file and unzip

![zip file](https://cdn.discordapp.com/attachments/961204775934890006/978735519678734346/Screenshot_2022-05-24_at_20.56.55.png)

**Choice 2**: Clone the repository 

![Clone repository](https://cdn.discordapp.com/attachments/961204775934890006/978734153497456770/Screenshot_2022-05-24_at_20.58.59.png)

Then, go to "Get from VCS" in android welcome screen 

![git clone](https://cdn.discordapp.com/attachments/961204775934890006/978747853725917184/Screenshot_2022-05-24_at_21.53.18.png)

press clone and add URL copied previously 

![Url](https://cdn.discordapp.com/attachments/961204775934890006/978737656781492314/Screenshot_2022-05-24_at_21.13.12.png)

## Get started with Android studio

Make sure you have SDK 11 installed. If not please follow this [SDK 11 installation guide](https://developer.android.com/about/versions/11/setup-sdk)

After completing all previous steps, open android studio and press on "**Open project**", find the file location(If cloned -> GitHub file) and navigate to **group12/carEshipApp**, then click "**Open**".

After opening the project successfully, go to "**File**" in menu bar and click on "**Sync Project with Gradle Files**"

![Sync Gradle files](https://cdn.discordapp.com/attachments/961204775934890006/978754743608418324/Screenshot_2022-05-24_at_22.21.24.png)

## Add virtual device
- Click on **Tools > Device Manager** from android studio main menu bar **or**  click on the device icon on android studio 

![Create device](https://cdn.discordapp.com/attachments/961204775934890006/978761825845923890/Screenshot_2022-05-24_at_22.48.50.png)

- Click on **create device**

![choose device ](https://cdn.discordapp.com/attachments/961204775934890006/978761825514565692/Screenshot_2022-05-24_at_22.49.11.png) 

- Select Phone.   
 **Note:** The operating device used through out the development of the app is Pixel_3a_API_32 
- Next, select a system image
- click **Finish**
- Lastly, Run the app using the created emulator


## Get started with SMCE

- Open the SMCE-Godot application and click on "**Start Fresh**" , then on "**+**"
- Navigate to **smartcar.ino** file(**group12>arduino>smartcar>smartcar.ino**), "**Open**" and "**Select**"
- Compile the sketch and you are good to **Start**!

## Get started with Emulator environment modification
 
- Open the folder careship-mod
- Locate the file: theCarEship2022world.pck
- Add theCarEship2022world.pck to the SMCE mods folder.
- In windows the SMCE mods folder can be located in this path: %APPDATA%\Godot\app_userdata\SMCE
- Restart the SMCE-Godot application.
- Choose the world option "careship/Careship" in the SMCE emulator.

