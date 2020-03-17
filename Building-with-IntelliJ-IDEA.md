# Table of Contents

- [Getting started](#getting-started)
- [Importing the project](#importing-the-project)
- [Installing Lombok](#installing-lombok)
- [Building the project](#building-the-project)
- [Running the project](#running-the-project)
- [Conclusion](#conclusion)
- [Troubleshooting](#troubleshooting)
  - [Missing git](#missing-git)
  - [Missing JDK](#missing-jdk)
  - [Client failing to start](#client-failing-to-start)

# Getting started

For working with this project, [IntelliJ IDEA](https://www.jetbrains.com/idea/download) is our recommended IDE and the one used by most collaborators. The free community edition has everything you'll need to start testing and contributing real improvements to the project.

You can build OpenOSRS locally using JDK 11 (or above) as the codebase supports language features up to Java 11. [RuneLite mixins](https://github.com/runelite/runelite/wiki/Using-RuneLite's-mixins) are the exception - these are are limited to Java 7.

Direct JDK 11 Download Links:  
Linux (x64) - https://bit.ly/30NCtps  
MacOS (x64) - https://bit.ly/30LmFDM  
Windows (x64) - https://bit.ly/2oNzf85  
Windows (x86) - https://bit.ly/34GqH2R

## Importing the project

 After launching IntelliJ IDEA for first time, you will see IntelliJ welcome window. You will now need to clone OpenOSRS repository from git:

 ![welcome-import-git](https://i.imgur.com/6xMT0uT.png)

 After clicking on that you will be greeted with prompt. You can either enter the OpenOSRS repository `https://github.com/open-osrs/runelite` or your own GitHub fork, if you've created one.

 **NOTE**: If you plan to make a Pull Request, you must fork the OpenOSRS repository, and clone from your fork.

 The prompt should look something like this (if you have issues with finding git.exe see [Troubleshooting](#troubleshooting) section):

 ![welcome-clone-project](https://i.imgur.com/ySb5fOL.png)

 Click _Test_ to verify if your entered URL is correct and then click on _Clone_. Now IntelliJ should start cloning the repository:

 ![welcome-cloning-project](https://i.imgur.com/yQUlS3h.png)

 After the cloning process is done you should be greeted with prompt asking you if you want to open the project, just click _Yes_:

 ![after-clone-yes-no](https://i.imgur.com/BOTzKCt.png)

 After clicking _Yes_ you might get greeted with another window, just click on _OK_:

![after-clone-yes-no2](https://i.imgur.com/DOADnms.png)

 If everything went well, you should be able to see something like this:

 ![after-clone-fresh-project](https://i.imgur.com/mgeqwVD.png)

## Installing Lombok

 When first viewing the project in IntelliJ IDEA you may come across this error:

 ![missing-lombok-errors](https://i.imgur.com/a1YDonV.png)

 This is because you do not have the [Lombok Plugin](https://plugins.jetbrains.com/plugin/6317-lombok-plugin) installed.

 Navigate to the **Plugins** tab under the **File > Settings** menu (**IntelliJ IDEA > Preferences** for Mac). Click the **Marketplace** button and search for **Lombok** to find it. Install the plugin and restart IntelliJ IDEA.

 ![installing-lombok](https://i.imgur.com/PxzpCcO.png)

 Success! You should no longer be getting `Cannot resolve symbol` or `Cannot resolve method` errors.

## Building the project

OpenOSRS is using [Gradle](https://gradle.org/) as build tool. It is used for dependency management, resource generation, running tests and any other tooling needed to properly build, run and deploy OpenOSRS.

So, to actually run OpenOSRS, we first need to invoke Gradle.

Locate _Gradle_ on right-side of the screen until you open something like this:

 ![project-gradle-view](https://i.imgur.com/bpiFeH5.png)

 Standard Gradle goal is _build_ so let's run that. Locate _Tasks_ project in dropdown and navigate to `Tasks -> build -> build` and right-click the option and select `Create runelite [build]`:

 ![create-gradle-build](https://i.imgur.com/Ad5r6Le.png)

 A window like this should pop-up.

 ![project-gradle-build-save](https://i.imgur.com/auIteqH.png)

 Tests are currently broken so it is necessary to add `-x test` to arguments to skip them (You can append `-x checkstyleMain` to `-x test` to skip checkstyles if you need to) and then press OK

 After press the icon that looks like a play button and wait until you have a build success

 ![project-gradle-build-run](https://i.imgur.com/0Z6FXFr.png)

 If you are having issues with missing JDK see [Troubleshooting](#troubleshooting) section.

 Now, we need to tell IntelliJ to pick up changes based on Gradle build (it should do that automatically, but sometimes it doesnt). So, still in same Gradle window, just click the Refresh icon:

 ![project-gradle-refresh](https://i.imgur.com/qUDDMRg.png)

## Running the project

  Running the project is very simple, simply do the same as the _build_ steps, but navigate to `Tasks -> openosrs-> run` instead, then set up this task like you would for _build_. Then you can run it, and OpenOSRS will open!

  If you are having any issues with this step see [Troubleshooting](#troubleshooting) section.

## Conclusion

   Success! You can switch between running the client and building the Gradle project by switching between the **RuneLite** configuration and your custom Gradle configuration (should be named _runelite [build]_ by default):

   ![select-run-config](https://i.imgur.com/v9ykw3M.png)

# Troubleshooting

## Missing git

  If you are getting error about `git.exe` (or `git` on linux and mac) missing, you will need to first download and install Git for your OS. Git is version control software and implementation that OpenOSRS uses to store and track history of it's source code. To download git, just [go here and select your OS version](https://git-scm.com/downloads).

## Missing JDK

   If you are getting errors about missing JDK, make sure to install JDK 11 (see start of this page) and then navigate to _File_ -> _Project Structure_ like this:

   ![missing-jdk-project-structure](https://i.imgur.com/IzAKzOH.png)

   Then press _+_ button and _Add JDK_ and locate directory of your installed JDK:

   ![missing-jdk-add](https://i.imgur.com/ZRHDAk3.png)

## Client failing to start

  If the client fails to boot or if the applet does not appear, try to rebuild the project by running the Gradle builder again. If that doesn't work, try closing IntelliJ and re-opening it again and running `RuneLite` class again. If that also doesn't work, feel free to ask for helping the discord server. Here are few helpful tips:

#### Enable annotation processing in settings

Open up settings and go to `Build, Execution, Deployment` -> `Compiler` -> `Annotation Processors` and then enable `annotation processing`

  ![enable-annotations](https://media.discordapp.net/attachments/575130572955975691/603811969858011138/unknown.png)

#### Make sure your branch is up to date with master

  To sync your fork simply run

    git checkout master && git fetch upstream && git rebase upstream/master && git checkout -&& git rebase -

  or update the project from IntelliJ:

  ![update-project](https://i.imgur.com/69R580v.png)

#### Run gradle with -x test

  Typically your build will look like `tasks: build` `Arguments: -x test`

  Happy development!

#### Check Gradle JVM Version

  If you are getting errors when trying to build with gradle make sure you're using the correct version of JDK in your gradle settings.

  Open up settings and go to `Build, Execution, Deployment` -> `Build Tools` -> `Gradle` -> `Gradle JVM`. Ensure you're using Java 11.

  ![gradle-jvm](https://i.imgur.com/wOUSp6l.png)


#### Check jre/lib/security/cacerts file

  If you are getting otherwise unexplained errors with Gradle, especially after updating/replacing openJDK installation. I was getting obscure errors about being unable to read file stream of "checkstyle.xml". Ended being because the xml doctype pointed to "https://checkstyle.org/dtds/configuration_1_3.dtd" which was unreachable.

It was only after nuking my .gradle and .m2 folders and trying to build from scratch that I received a useful error message.

```
Exception in thread "main" javax.net.ssl.SSLException: java.lang.RuntimeException: Unexpected error: java.security.InvalidAlgorithmParameter
Exception: the trustAnchors parameter must be non-empty
```

I managed to fix the problem by copying the cacerts file from IntelliJ's default jre to openjdk-9/lib/security and overwriting the existing file. 

_Credits to [JourneyOver](https://github.com/JourneyOver) for this article._