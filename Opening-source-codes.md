This project has two main subprojects SMPanel and SMClient.
# SMPanel
It is a graphical (Administrative) interface that allows you to create, manipulate, delete and view shared memories, as a help to the user, (Since all this can be done directly using the shared link library).
This project was carried out in **C++ builder 6** so that in order to be analyzed and modified as required by the user, just open the project (file smProject.bpr) in the indicated IDE.

**Note:** In the "SMPanel" project folder you will find a dll called smClient.dll, it is the proposed dll to be used, only a copy of it is attached in this folder to be used. The library was compiled for **32bits applications and with the calling conventions __cdecl.**

<img src="https://github.com/EliGor1989/sharedMemoryClient/blob/master/Images/CppBuilder.jpg" width="800" />

# SMClient
This project is responsible for generating the shared link library, the generated file will depend on the compilation settings and the calling convention. 

Let's review the main features of the project one by one.
### Integrated Development Environment - CodeLite and MinGW
The CodeLite IDE has been used in its version 14, it has been tested on both Windows X86 and X64 architecture, [CodeLite can be downloaded here](https://downloads.codelite.org/).

When you open CodeLite, the Wizard will run to find the compilers that are installed on your computer, **the project used the TDM-GCC MinGW-32 and TDM-GCC MinGW-64 compiler** in its version 5.1.0-2, which corresponds to support for both 32Bits and 64Bits (First install MinGW/TDM and then Install MinGW-W64/TDM64), [TDM-GCC installer can be downloader here](https://jmeubank.github.io/tdm-gcc/download/). We have installed it in C:\TDM-GCC-32 and C:\TDM-GCC-64 with the default settings.

When we have installed MinGW-TDM we open CodeLite and look for the new compilers for this we go to **_Settings->Build Settings_** here we see an icon of a magnifying glass, when you click we will see a pop-up screen with the list of compilers found, there you must To be listed our MinGW in the versions that we have installed, if you have recognized them we only click on OK, this will add the new compilers found and they will be listed on the left side, we click on OK and that's it.

<img src="https://github.com/EliGor1989/sharedMemoryClient/blob/master/Images/MinGW.jpg" width="600" />

After this CodeLite is ready to open our Workspace, we **open our smClient.workspace and we will have two projects available**, one that generates the libraries in its different calling conventions and another project that generates a specific library for Java.

### Workspace structure
The project is based on two main files, both source code and headers:
* functions.h
* functions.c
<img src="https://github.com/EliGor1989/sharedMemoryClient/blob/master/Images/Structure.jpg" width="800" />

These files contain the functions of creation, manipulation, access, writing, reading and release of shared memories, that is, it is the core of the project.
**NOTE:** It was created in this way to be able to reuse the functions in other projects, so these files will be imported both in C/C++ projects, in the generation of the standard library and generation of the library for JAVA.

### smClient Project
This project only includes the aforementioned files (functions.c and functions.h) and only adds the lines of code necessary to generate the desired library. **The files that generate the dynamic link library are smClient.h and smClient.c**

**_To generate our library we depend on 2 parameters, the architecture and according to that the calling conventions._**
##### The architecture
Right click on the proyect **smClient->Settings** and then on the left side we choose **General**, there we can see that the settings are specified to generate a _**Dynamic Link Library**_ and a little below we can choose the _**Compiler**_, in which we choose if we want to compile for Windows 32Bits or 64 Bits (Remember that we use MinGW).

<img src="https://github.com/EliGor1989/sharedMemoryClient/blob/master/Images/smClientSettings.jpg" width="800" />

#### Calling Conventions
This parameter is important only for the generation of 32-bit libraries, since for 64-bit libraries it does not matter the calling convention that we specify the system will create the same library with _the Application Binary Interface (ABI) feature._

All calling convention analyzed are included, it will only be necessary to comment on the one you wish to use in the compilation process, this lines are in _smClient.h_ file.
```Cpp
//#define CONVENTION __fastcall
//#define CONVENTION __cdecl
//#define CONVENTION __stdcall
```

### smClientJava Project
If we do not have to configure the Path to the Java JDK installation folder, it will give us the following error.

**jni.h: No such file or directory**

What we must do is download and install JDK if we do not have it installed, we can download it here https://www.oracle.com/java/technologies/javase-jdk13-downloads.html

After having installed it, we must review the settings of our project "smClientJava", right click `smClientJava-> Settings` then in the left panel we choose `Compiler`, and we must check if we have correctly added the path in `Include Paths`, the folder path must be entered `include `and `win32 `(If we are on a 64-bit Windows system), Example of a JDK version 12 on Windows 64Bits.

Click on the three points on the right to edit, in the pop-up screen we have the following configuration (which must be modified depending on the installation path of your system)
```
.
C:\Program Files\Java\jdk-12.0.2\include
C:\Program Files\Java\jdk-12.0.2\include\win32
```
Then we click on `OK`, and then again on `OK` and we must have it configured, right click on the project and choose Rebuild, and it must already compile correctly, to choose if we want to compile for 32 bits or 64 bits, we follow the same steps mentioned For the previous project, it is enough to change the Compiler between TDM-GCC-32 or TDM-GCC-64.
