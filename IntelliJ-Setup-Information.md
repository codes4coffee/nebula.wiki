I updated web.xml to fix the class issues. So here's everything you need to get the server running:

## Adding Tomcat to IntelliJ

* Open File > Settings > Build, Execution, Deployment > Application Servers. Select + > Tomcat Server. ***Not TomEE***. Point IntelliJ to wherever you unzipped the Tomcat server files. For this project, we should use Tomcat 9.0.x. Your version may work, but if you run into errors you might want to use that version. After that just click OK.

## Setup

* Open File > Project Structure > Libraries. You need to add a new library if one is not already there. Point it to `%PROJECT_ROOT%\web\WEB-INF\lib`. This will make sure that the MySQL Connector JAR is imported into IntelliJ for code completion.
* Still in the Project Structure window, open the Modules tab. Under the nebula folder you should see only one module called *Web*. If there is anything else you can delete it. The Web Module Deployment inside the Web module should point to the `web.xml` file inside your `WEB-INF` directory.
* Still in the Project Structure window, open the Artifacts tab. If there is an error at the bottom complaining about `lib` being missing, just click fix > add to artifact. If you have nothing there, click + > Web Application Exploded > from modules. Nebula should be selected, just click OK. That should be all you need.
* Still in the Project Structure window, open the Project tab. You *MUST* be using a 1.8.x_xxx version of the Java SDK. You can add a new one here if needed. Just install the newest version of Java 1.8 from Oracle and point IntelliJ to its installation directory.

## Deployment

* Open Run > Edit Configurations. You need to add a new Tomcat server configuration. Click + and select Tomcat server > Local. It should autoselect Tomcat 9.0.x from step 1, but if not you can do that manually under Application Server.
* At the bottom, click the + and select Build Artifacts. Select the `nebula:war` exploded artifact we defined in section 2.
* In the Deployment tab of the same window, make sure the application context of the nebula artifact is set to `/`. Otherwise it will put your web server in a sub-directory.
* Finally make sure the order in the bottom of the window is set to build first (green hammer) and then build the artifact (red present). This makes sure it recompiles your code before attempting to generate the web application. If you're missing build, you can add it with the + and drag it to the top.

After the above, you should be able to click the green arrow at the top of the IntelliJ main window to compile and deploy your code. This assumes MySQL is already set up from the professor's instructions on eLearning.