Note: this tutorial does not contain info on how to download from GitHub.
1. Set up GitHub and get the "2018Season".
2. Open terminal.
3. Go into TestBench Directory.
4. Once in the directory, type "./gradlew idea".
5. Double check that IntelliJ is closed, then open it. If it was already open, restart the program.
6. Import the TestBench folder into IntelliJ by clicking on 'Import Project' from the main menu of IntelliJ. Most of the steps can remain as the default. On the SDK step, if JDK is not automatically found, ask somebody for help.
7. After Importing, there will be an error in the bottom right corner. Click on "Import Gradle project."
8. Check "Use auto-import" and "Use Gradle wrapper task configuration".
9. Click OK.
10. Open the terminal in IntelliJ (button should be near bottom left of screen) and type "./gradlew build". This compiles the code (do not change directories. If you do change directories, go back to TestBench.)
11. If the build was successful, you have successfully installed IntelliJ and imported the TestBench project!

(Deploying code still needs its own wiki page)