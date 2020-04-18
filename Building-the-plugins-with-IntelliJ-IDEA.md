# OpenOSRS Plugins

This guide requires you to have built the OpenOSRS Client already, if not, please follow this guide: [Building with IntelliJ-IDEA](https://github.com/open-osrs/runelite/wiki/Building-with-IntelliJ-IDEA)

Warning: This guide is not setup to be used with GitHub as I don't personally use it, if someone wishes to edit the guide to please feel free to do so.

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

![9.](https://thumbs.gfycat.com/RepentantNeglectedGopher-size_restricted.gif)

10. In the Gradle tab, you should now have both `OpenOSRS` and `OpenOSRS Plugins`.

![10.](https://i.imgur.com/LYF6HQF.png)

11. In the Project tab on the left hand side, expand the `plugins [OpenOSRS Plugins]` and scroll down to the bottom until you find `build.gradle.kts`, double left click it.

![11.](https://thumbs.gfycat.com/ThunderousTemptingGrayfox-size_restricted.gif)

12. The file `build.gradle.kts` will have opened in IntelliJ IDEA, scroll down until you see `into("../release/")`.

![12.](https://i.imgur.com/TR47KP6.png)

13. Choose a folder path of your preference and replace `../release/` with it, for example `C:/Users/TOM-PC/IdeaProjects/plugin jar` **Make sure you replace \ with /.**

14. You can now close the `build.gradle.kts` file. Open the Gradle tab on the right side, and expand OpenOSRS > Tasks > build, and right click the build file, select `Edit runelite[build]` _(If there is only create, choose that option instead, although if you following the Client build guide in the link above, it should be edit.)_
If you cant find `Edit runelite[build]` try looking at the top right of the page. There should be a dropdown menu, select edit configurations.

![14.](https://i.imgur.com/z9FrrPh.png)

15. The `Edit Run Configuration` 'runelite [build]' menu should now be open, inside the Arguments text box, replace `-x test` with `publishToMavenLocal :runelite-client:publishToMavenLocal :runelite-api:publishToMavenLocal :http-api:publishToMavenLocal -x test -x checkstyleMain`.

16. Left click the + icon below the `Before launch: Activate tool window` tab, and select `Run Gradle task`.

![16.](https://i.imgur.com/UllBCf5.png)

17. Click the Folder icon with the blue square, scroll down and select OpenOSRS Plugins. Inside the Gradle project: text box should now say `plugins`, in the Tasks: text box, enter `build`, in the Arguments: text box, enter `-x test -x checkstyleMain`. Repeat this step, but instead of `plugins` in the Gradle project text box, select the client and it will display `runelite`. In the Tasks edit box, you need to select the `publishToMavenLocal` task.

If done right, you should see the same as the picture below.

![17.](https://i.imgur.com/sj3ywkq.png)
![17.](https://i.imgur.com/YV2oyln.png)

18. Press OK. If you have followed step 14-18 correctly, your runelite [build] should look like the picture below, if so, click OK.

![18.](https://i.imgur.com/5QZVJ6y.png)

Congratulations, you have now build the OpenOSRS Plugins. Earlier when you replaced `release` with your path of choice in the `build.gradle.kts` file, that's where the .jar files will be located, don't forget to copy and paste them into your `.runelite/externalmanager` folder to see the changes you have made.

### The following is optional:

19. To test that the OpenOSRS Plugins are building with IntelliJ IDEA, you can test this by editing a plugin. In the Projects tab on the left side, expand `plugins [OpenOSRS Plugins] > bank > src > main > java > net.runelite.client.plugins.bank and open BankConfig. Edit `Show Values`, to say `Show Values TESTING BUILD`.

![19.](https://i.imgur.com/wVob3xB.png)

20. Open the Gradle tab on the right, expand `OpenOSRS > Tasks > build` and right click on the build tab, select `Run 'runelite [build]'

21. Earlier when you replaced `release` with your path of choice in the `build.gradle.kts` file, that's where the .jar files will be located, don't forget to copy and paste them into your `.runelite/externalmanager` folder to see the changes you have made. In this case, we will be moving the bank-x.x.x.jar file.

![21](https://i.imgur.com/ibo6z4o.png)

22. Start a new OpenOSRS Client (inside of IntelliJ IDEA or by running the OpenOSRS.exe), open the plugins tab, and enter the Bank configuration menu, you should see your changes:

![22.](https://i.imgur.com/JpP9YjT.png)
