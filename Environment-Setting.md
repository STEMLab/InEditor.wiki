First of all, you need to set the environment for editing.<br>
In order for you to use InEditor sufficiently, you must install **InFactory** that a restful server and library to create OGC IndoorGML. Additionally **InViewer-Desktop** for visualizing OGC IndoorGML data.



## [InEditor](https://github.com/STEMLab/InEditor.git)
### Prerequisites
1. OS : Windows recommended. The exe file based on the Windows([val3dity](https://github.com/tudelft3d/val3dity.git)) is used for simple geometry validation.
2. Node.js : You need to install Node.js and set PATH
    * [link](https://nodejs.org/)

### Installation
1. Clone or Download InEditor repository.
    ```
    git clone https://github.com/STEMLab/InEditor.git
    ```
    <img width="80%" src="https://github.com/STEMLab/InEditor/blob/master/assets/readme/07_download.PNG" style="margin:10px"></img>
2. Install NPM packages
    ```
    npm install
    ```
3. Start server
    ```
    npm start
    ```
4. Launch a web browser and open InEditor `http://127.0.0.1:5757`
    <img src="https://user-images.githubusercontent.com/16831323/56890207-c9de7380-6ab3-11e9-8c00-0ad1784f78a2.png" title="2_1_1_InEditor"/>




## [InFactory](https://github.com/STEMLab/InFactory.git)
### Prerequisites
1. Maven : over 3.5 version. You need to install Maven and set MAVEN_HOME & PATH. 
    * [download link](https://maven.apache.org/download.cgi)
    * How to set MAVEN_HOME : [link for Window](https://www.mkyong.com/maven/how-to-install-maven-in-windows/) , [link for Linux](https://maven.apache.org/install.html)
2. Java : JDK over 1.8 version. You need to install JDK and set JAVA_HOME & PATH. 
    * <i>JAVA 8 is not working at the upper version.</i>
    * [link](https://www.oracle.com/kr/java/technologies/javase/javase-jdk8-downloads.html)
    * How to set JAVA_HOME : [link](https://docs.oracle.com/cd/E19182-01/820-7851/inst_cli_jdk_javahome_t/)
### Installation
1. Clone or Download InFactory repository.
    * Download project : You can download zip file from https://github.com/STEMLab/InFactory
    * Clone
        ```
        git clone https://github.com/STEMLab/InFactory.git
        ```
2. Build Project : Open command prompt on project folder and build project
    * If you install mavend and set PATH,
        ```
        mvn clean install
        ```
    * If not,
        ```
        ./mvnw clean install
        ```
3. Start API Server : Start server
    * If you installed maven and set PATH,
        ```
        mvn jetty:run "-Djetty.port=9797"
        ```
    * If not,
        ```
        ./mvnw jetty:run "-Djetty.port=9797"
        ```
    <img src="https://user-images.githubusercontent.com/16831323/56890467-80425880-6ab4-11e9-974f-03f07593e71b.png" title="2_1_2_InFactory"/>


## [InViewer-Desktop](https://github.com/STEMLab/InViewer-Desktop.git)
A Unity3D based viewer for visualizing OGC IndoorGML data.<br>
If you familiar with Unity3D and want to use more detail functionality, you can use Unity3D editor mode.<br>
If not you can use viewer by executing the compiled binary file.

<img src="https://user-images.githubusercontent.com/16831323/56895033-b555a780-6ac2-11e9-9630-27ddf8ee6479.png" title="2_1_4_inviewer" width="80%"/>

### Using Unity3D editor mode
1. Prerequisites
   * Unity3D >= ^2018.3.0f2
      * [download link](https://unity3d.com/get-unity/download)
2. Installation
    1. Clone or Download InViewer-Desktop repository.
        * Download project : You can download zip file from https://github.com/STEMLab/InViewer-Desktop
        * Clone
            ```
            git clone https://github.com/STEMLab/InViewer-Desktop.git
            ```
    2. Run Unity3D -> Open this project
    3. (In unity3D) Open scene file (/Assets/Scenes/Main)
    4. Play "Menu -> Edit -> Play (Ctrl + P)"


### Execute compiled binary
1. Installation
    1. Clone or Download InViewer-Desktop repository.
        * Download project : You can download zip file from https://github.com/STEMLab/InViewer-Desktop
        * Clone
            ```
            git clone https://github.com/STEMLab/InViewer-Desktop.git
            ```
    2. Goto [Source/Compiled] Folder
    3. Run "InviewerDesktopGUI.exe"



## [InViewer](https://github.com/STEMLab/InViewer.git) [_NOT RECOMMENDED_]

Web-based indoor GML viewer. It is useful for viewing simple data, but because it is an early version, it has errors and limited functionality. If you want to view the 3D view without creating an IndoorGML file in the middle of data generation, you may want to install this.
1. Prerequisites
   * Node.js
2. Installing
    1. Clone or Download InViewer repository.
        * Download project : You can download zip file from https://github.com/STEMLab/InViewer
        * Clone
            ```
            git clone https://github.com/STEMLab/InViewer.git
            ```
    2. Install NPM packages
        ```
        npm install
        ```
    3. Start server
        ```
        npm start
        ```
    4. Launch a web browser and open InViewer  `http://127.0.0.1:3000`

<img src="https://user-images.githubusercontent.com/16831323/56890600-e29b5900-6ab4-11e9-8845-89ed6af5023d.png" title="2_1_3_InViewer"/>





<br>
<br>
<br>

