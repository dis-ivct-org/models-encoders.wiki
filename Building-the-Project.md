Pre-Requisites:
Java SDK 1.8+
Gradle 5.1+ or an internet connection to download the wrapper dependencies

Steps:
1) Make sure the gradle files point to your local path for the open-dis libraries.

In models-encoders/IVCT_DIS_plugin/IVCT_DIS_plugin.gradle :

compile files ("\\YOUR_PATH_HERE\\openDis\\open-dis_4.16.jar")
compile files ("\\YOUR_PATH_HERE\\openDis\\dis-enums_1.1.jar")

2) Build/compile the project. From the main models-encoders/ folder, run:
gradlew build

3) Install the libraries to make them accessible to the other projects. From the same model-encoders folder, run:
gradlew install 


