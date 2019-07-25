

# Getting started

### Users who build RuneLitePlus will have to re-import the project using the Gradle structure.  
Create a new execution configuration, select the root project and run the "build" task.  
Tests are currently broken so it is necessary to use the "-x test" argument to skip them.  

Additionally, you will want to enable annotation processing in settings like so:
![AnnotationProc](https://media.discordapp.net/attachments/575130572955975691/603811969858011138/unknown.png)

## An issue is currently known 
[Gradle: Daemon not releasing file locks. #1119](https://github.com/runelite-extended/runelite/issues/1119)  
This is an intermittent bug that makes it impossible to rebuild after a failed build  
  
It is rather easy to work around by opening Task Manager and killing java processes  
that aren't idea (the Gradle daemon), then running the clean build tasks again.  