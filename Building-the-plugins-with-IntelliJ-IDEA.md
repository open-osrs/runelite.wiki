# OpenOSRS Plugins

This guide requires you to have followed the [Building with IntelliJ-IDEA](https://github.com/open-osrs/runelite/wiki/Building-with-IntelliJ-IDEA) article.

## Configure IntelliJ

It is recommended to set the `external.system.substitute.library.dependencies` setting which allows IntelliJ to associate the client and plugins repositories with each other. To do so press **Ctrl+Shift+A** and enter `registry` and press enter.

Locate `external.system.substitute.library.dependencies` in the list, check the box and restart IntelliJ.

## Configure client build

The client build must be configured to publish the required artifacts to your local maven repository. This will allow the plugin builds to use these artifacts.

Edit the build configurations:

![edit-build-config](https://i.imgur.com/6RMgH66.png)

And ensure the `runelite [build]` configuration has the following **Tasks**:

```
build publishToMavenLocal :runelite-client:publishToMavenLocal :runelite-api:publishToMavenLocal :http-api:publishToMavenLocal
```

Press **Ok** and run the `runelite [build]` configuration. You will have to re-run this whenever you make code changes to the client which you require from a plugin.

## Initial plugin repository setup

Once this is complete and the build succeeded go to **File > Close project**

Back at the IntelliJ welcome screen choose **Get from Version Control** and clone the https://github.com/open-osrs/plugins repository. Take note of where it is downloaded to.

Wait for IntelliJ to finish importing, indexing, updating dependencies, etc (see status in the bottom right).

Go to **File > Close project** and choose the **OpenOSRS** project (the client).

## Adding plugins to the client build

Expand the **Gradle** panel on the right side of the IntelliJ window. Click the **+** symbol and navigate to the plugin repository folder, and select the `build.gradle.kts`

Wait for the import to complete, then in the **Gradle** panel navigate to **OpenOSRS Plugins > Tasks > build > build**, right-click and select `Create 'plugins [build]'`.

Change **Tasks** to: `build copyDeps publishToMavenLocal`

You may also choose to skip the tests by changing **Arguments** to: `-x test`

Press **Ok** and run the build to verify.

## Using your locally built plugins

There are several options to actually play using the plugins you just built.

### Manual copy

The most simple option is to manually copy the plugin files from the `plugins/release` folder into your `$HOME/.runelite/externalmanager` folder.

### Automatic copy

You can have Gradle automatically copy the plugin file to your externalmanager folder every time you build. To do so modify your `plugins [build]` configuration and add `-PreleaseToExternalmanager=all` to **Arguments**. Alternatively you can provide a comma-separated list of plugin names to copy (e.g. `-PreleaseToExternalmanager=worldmap,xpglobes`).
