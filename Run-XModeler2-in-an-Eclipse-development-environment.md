The following instructions describe how to check-out the current XModeler2 sources from the Git project repository and run XModeler2 from inside an Eclipse development environment. They have been tested with an Eclipse Standard 4.4 (Luna) distribution (since version 4.4.1 named Eclipse IDE for Eclipse Committers distribution) from http://eclipse.org/downloads/ using a new empty workspace. Other versions are likely to work, because XModeler2 no longer makes use of specific Eclipse functionality, and does not require to use any pre-packaged Eclipse distribution.

Before starting Eclipse, check if there is a git/ folder already existing in your home-directory, and if so, make sure there are no sub-folders git/XMF/ and git/Mosaic/ already in it, otherwise rename or remove them. In these folders, Eclipse's Git plug-in will store the project files and maintain its local repositories.

1. Start Eclipse, and switch to the Git perspective.

2. Select "Clone a Git repository" and enter the URL https://github.com/xmf-xmodeler/XMF.git for cloning. If you have github user credentials with writing permission to the repository, enter your username and password in the "Authentication" section. Hit "Next" two times, check "Import all existing projects after clone finishes", then click "Finish".

3. Click the button "Clone a Git repository and add the clone to this view" (displayed as a repository symbol with a round blue arrow) on top of the Git Repositories view, and clone from the URL https://github.com/xmf-xmodeler/Mosaic.git in the same way as above.

4. Switch back to the Java perspective. The above steps have also checked-out a documentation project named Book, which is not required and may be disabled by right-click/Close Project.

5. If you are working on a Windows 64 bit system, on Linux, or MacOSX, right-click the GUI-XMF2 project, choose Properties, in the Java Build Path section select the Libraries tab, remove the entry org.eclipse.swt.win32.win32.x86_3.7.2.v3740f.jar, and add via "Add Jars..." the file GUI-XMF2/libs/swt-3.7.2-XXX-YYbit-debug.jar suitable for your system.

6. In case you are using an operating systems other than Windows, Linux, or MacOSX, download the corresponding SWT 3.7.2 binary library file for your system from the bottom of the page http://archive.eclipse.org/eclipse/downloads/drops/R-3.7.2-201202080800/, unpack it, and copy the file swt-debug.jar to git/Mosaic/lib/. In Eclipse, refresh the lib/ folder in the GUI-XMF2 project (select it and hit F5), then include swt-debug.jar into the build path after removing org.eclipse.swt.win32.win32.x86_3.7.2.v3740f.jar as described in the previous step.

7. Edit the file GUI-XMF2/ini.txt and adapt the paths for the entries "-arg/home" and "-images" according to the location of your git/XMF/com.ceteva.xmf.system/ folder. The entries "-arg/images", "-arg/initFile", and "-arg/projects" are optional and can either be set to paths of your choice, or may be commented out.

8. Start XModeler2 for the first time by right-clicking on the GUI-XMF2 project, Run as.../Java Application, and select "Main - uk.ac.mdx.xmf.swt.demo" from the list of available main classes. After this, the application will be included in Eclipse's run history list and can quickly be started by pressing the round green "Run" button in the Eclipse toolbar. 