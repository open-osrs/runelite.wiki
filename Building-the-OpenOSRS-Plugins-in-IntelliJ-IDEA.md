# OpenOSRS Plugins

This guide requires you to have built the OpenOSRS Client already, if not, please follow this guide: [Building with IntelliJ-IDEA](https://github.com/open-osrs/runelite/wiki/Building-with-IntelliJ-IDEA)

## Detailed Guide:

1. Open Intellij IDEA and click **Get from Version Control**

![1.](https://i.imgur.com/gDRO6qx.png)

2. In the URL text box, enter `https://github.com/open-osrs/plugins`

![2.](https://i.imgur.com/M0xC75X.png)

3. Click **Yes** in the 'Checkout From Version Control' Popup.

![3.](https://i.imgur.com/psMzdys.png)

4. Wait for the plugins to import.

![4.](https://i.imgur.com/LUIpA8O.png)

5. When the plugins have been imported, you should see multiple errors with a red exclamation mark at the bottom of Intellij IDEA. Ignore those for now.

![5.](https://i.imgur.com/Zp0iz6a.png)

6. Select the top left option: File > Close Project.

![6.](https://i.imgur.com/6ndAI0Q.png)

7. You should now be met with the `Welcome to IntelliJ IDEA` screen, if not, open up the IntelliJ IDEA program and you should see both `OpenOSRS Plugins` and `OpenOSRS` in the left hand side of the Welcome Screen. Select the `OpenOSRS` option.

![7.](https://i.imgur.com/yygE6QX.png)

8. Open the `Gradle` tab on the right hand side and you should see the `OpenOSRS` client on it's own.

![8.](https://i.imgur.com/iLiY8FF.png)

9. Press the + button and navigate inside the `plugins` folder. Scroll down past the plugins and select the `build.gradle.kts` file.

![9.](https://thumbs.gfycat.com/RepentantNeglectedGopher-mobile.mp4)

10. In the Gradle tab, you should now have both `OpenOSRS` and `OpenOSRS Plugins`.









publishToMavenLocal :runelite-client:publishToMavenLocal :runelite-api:publishToMavenLocal :http-api:publishToMavenLocal -x test -x checkstyleMain


https://github.com/TomMartow/external-plugin-OpenOSRS

## Quick Guide: