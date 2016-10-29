This is a guide for setting up your development environment for the first time. What follows is one way you can get the control software set up on your computer. Some of these programs are required but for some of them you can just use whatever you're comfortable with.

### Java

If you don't already have java set up on your computer, you'll need to download the Java Development Kit (JDK) and install it. Download the latest version [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

### Git

Git is the version control software we use to manage our code. You can download Git [here](https://git-scm.com/downloads). Once git is installed, you can do a `git clone` to download the control software to your computer. Open the command line and `cd` to the directory where you want to keep the control software. Type in `git clone URL` where URL is the project repository URL. You can get the URL from the [project GitHub page](https://github.com/EasternEdgeRobotics/2016).

[![repo URL][1]][1]

This is where to find the URL for the control software repository.

[![git clone terminal output][2]][2]

Your command line output should look something like this.

### Eclipse

Eclipse is an Integrated Development Environment (IDE) and it's where you will be spending most of your time working on the control software. You can download it [here](https://eclipse.org/downloads/). When you open Eclipse for the first time, it will ask you to select a workspace. Choose the directory where you did your `git clone`, for me it's `Users/Connor/Documents/sample-workspace`. Now that Eclipse is open, create a new project for the control software. Create a new java project and for the project name type "2016". Eclipse should detect that you already have code in the 2016 folder and create the project accordingly. Click "Finish" to create the project. You'll see that the software has a lot of errors, we'll get to those later.

[![new project][3]][3]

The "New Project" window should look like this.

### Gradle

Gradle is a program we use to manage the project. It manages the libraries we use and it will compile, test, and distribute the control software all at once. Rather that use Gradle at the command line, we're going to get the Gradle Eclipse plugin that will let us do Gradle commands from within Eclipse. In Eclipse select `Help -> Eclipse Marketplace` up top to open the Eclipse Plugin Marketplace. Search "gradle" in the marketplace and install "Buildship Gradle Integration".

[![gradle plugin][4]][4]

This is what the Eclipse Marketplace looks like.

Once the plugin is installed, we need to tell Eclipse how to build our project using Gradle. Click the dropdown next to the green run arrow at the top of Eclipse and select "Run Configurations". Right click "Gradle Project" on the right and select "New". Give the new run configuration a name like "build" or "gradle build". In the "Gradle Tasks" section, simply type "build" and for the working directory put in the "2016" folder holding the control software. Click "Apply" and "Run" to save your configuration and build the project. You'll see that although Eclipse shows a bunch of errors, the gradle execution in the bottom shows a successful build (all green bubbles). To start getting rid of the import errors, right click "2016" in the package explorer and select `Configure -> Add Gradle Nature`. This helps Eclipse find all of the libraries being added via Gradle.

[![gradle run configuration][5]][1]

Your run configuration should look like this.

### Kotlin

The remaining errors in Eclipse should be import errors on the `rov.value` classes being imported. This is because in the control software, we use Kotlin files for our data types. Eclipse doesn't understand this by default so we have to add the Kotlin Eclipse plugin. Just like with the Gradle plugin, go to the Eclipse Marketplace and install "Kotlin Plugin for Eclipse". Once it is installed, right click "2016" in the package explorer again and select `Kotlin -> Add Kotlin Nature`. This tells Eclipse our project uses Kotlin and gets rid of (almost) all of our errors.

The remaining errors are strange Eclipse access errors. To get rid of these, we create a new access rule for the java standard library. At the top of Eclipse, select `Project -> Properties`. In the properties window, click "Java Build Path" on the right then click "Libraries" up top. Click the drop down next to "Java Standard Library" and select "Access Rules". Click the "Edit" button then click the "Add" button in the new window. In the new access rule window, set the resolution to accessible and type "**" for the rule pattern. Now you can "Okay" your way out of the windows and your workspace should be clean. 

[![build path libraries][6]][6]

This is where you find the build path library settings.

[![access rule][7]][7]

This is what your access rule should look like.

  [1]:https://cloud.githubusercontent.com/assets/10786351/19413125/a10c83c2-92ff-11e6-9af2-d510f7551b29.png
  [2]:https://cloud.githubusercontent.com/assets/10786351/19413130/a1105218-92ff-11e6-9584-8edd03c42aed.png
  [3]:https://cloud.githubusercontent.com/assets/10786351/19413126/a10e7736-92ff-11e6-8c07-d786e32ef47a.png
  [4]:https://cloud.githubusercontent.com/assets/10786351/19413127/a10ec664-92ff-11e6-8eb9-f2f260566188.png
  [5]:https://cloud.githubusercontent.com/assets/10786351/19413129/a10f73ac-92ff-11e6-87cb-af8f84bbaf6b.png
  [6]:https://cloud.githubusercontent.com/assets/10786351/19413128/a10eee32-92ff-11e6-80cf-6d098e3b4038.png
  [7]:https://cloud.githubusercontent.com/assets/10786351/19413131/a11969f2-92ff-11e6-9948-37ab8f62df08.png