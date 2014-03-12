# Installation Guide for Windows
Based on. - [Atlassian Guide ](https://developer.atlassian.com/display/DOCS/Set+up+the+SDK+Prerequisites+on+a+Windows+System). See their page for more detailed instructions.

Using java version [jdk1.7.0_51](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html), atlas sdk version [4.2.12](https://marketplace.atlassian.com/download/plugins/atlassian-plugin-sdk-windows) and Eclipse version [Juno Service Release 2](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/junosr2)

##Part 1
### Step 1: Make sure JDK is installed.
1. Run cmd -> type javac -version.
2. Check if JAVA_HOME is set -> type(in cmd) echo %JAVA_HOME%
3. If java isn't installed. [Download link for the JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

### Step 2: Set the JAVA_HOME system variable.
1. Locate the JDK folder on your system. Default is c:\Program Files\Java\jdk_version. Copy the path to the folder.
2. Right click My Computer.
3. Choose Properties and click on Advanced system settings.
4. Click Enviroment Variables button.
5. Locate the System variables section and click New.
6. Enter JAVA_HOME in the Variable name and paste the path to the JDK in Variable value field.
7. Press OK to close this dialog and the again to close System Properties.

### Step 3: Adding JAVA_HOME\bin to Path.
1. Right click My Computer.
2. Choose Properties and click on Advanced system settings.
3. Click Enviroment Variables button and locate System variables.
4. Locate and select Path environment variable.
5. Click Edit.
6. Move your cursor to the very end of the line and add the following line: ;%JAVA_HOME%\bin
7. Press OK all of the dialogs are closed.
8. Open cmd and type javac -version.

## Part 2

### Step 1: Download and install the Atlassian SDK.
1. [Download the SDK.](https://marketplace.atlassian.com/download/plugins/atlassian-plugin-sdk-windows)
2. Launch the EXE file.
3. Follow the prompts to install. (next > next > next...)
4. You might have to restart.

### Step 2: Verify the SDK is configured correctly.
1. Run cmd and type atlas-version and it should output something similar: 
![cmd output](http://i.imgur.com/i4lv97u.png?1?6679)
2. Review the output of the atlas-version command and make sure mvn executable is called from the SDK.

### Step 3: Giving it a go.
See step 3 [here](https://developer.atlassian.com/display/DOCS/Explore+the+Installed+SDK+and+the+atlas+Commands) for simple atlas command to try. Create their "helloworld" plugin.

## Part 3

### Step 1: Eclipse IDE
[See Atlassian page for detailed instructions](https://developer.atlassian.com/display/DOCS/Set+Up+the+Eclipse+IDE+for+Windows#SetUptheEclipseIDEforWindows-Step4:InstalltheMavenEclipsePlugin). 

If you still have trouble building due to Maven library dependencies, navigate to the HTS project folder and run `atlas-mvn eclipse:eclipse`