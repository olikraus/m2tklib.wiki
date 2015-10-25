**Install m2tklib and u8glib: Tutoral and Step by step instructions for Atmel Studio 6**


# Extract Files

Extract files from the m2tklib\_avr zip-archive

# Start Atmel Studio 6 and create a new project

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/002.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/002.png)

# Create a new project
  * Choose "GCC C Static Library Project"
  * Choose and remember a name. This name is needed more often in this installation guide. The name "m2u8" will be used for the rest of this guide.
  * Enable "Create directory for new solution"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/003.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/003.png)

## Device Selection
In the Device Selection choose your device (here: ATmega328)

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/004.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/004.png)


Atmel Studio 6 creates the solution and the project. The file m2u8.c can be removed.

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/005.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/005.png)

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/006.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/006.png)

## Add Library Files
Add the library files to the static library project "m2u8". Right click on project name, Add Existing Item...

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/007.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/007.png)

Mark all files, press "Add".

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/008.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/008.png)

The solution explorer should look like this:

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/009.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/009.png)

# Edit Project Properties
![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/010.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/010.png)

Configuration: All Configurations

## Tab: Toolchain, Symbols
Add Symbol "F\_CPU=8000000UL" for a CPU which runs at 8MHz. Use a different value if your target system has a different CPU speed.

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/011.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/011.png)

## Tab: Optimization
  * Optimization Level: Optimize for size
  * Other optimization flags: -fdata-sections
  * Enable "Prepare functions for garbage collection"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/012.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/012.png)

# Create Example Project

## Add New Project
Create a new project for one of the examples. Here: "file\_select". Right click on the solution, "Add New Project".

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/014.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/014.png)

## GCC C Executable

Enter the name of the new GCC C Executable Project ("file\_select")

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/015.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/015.png)

Select a device as seen above.

## Remove Generated File

Remove the automatic generated file.

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/016.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/016.png)

## Add Example Code ("file\_select")

Add existing item: Add the file\_select.c file from the example directory

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/017.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/017.png)

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/013.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/013.png)

Result should be:

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/018.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/018.png)

# Project Dependencies
Set the project dependencies for "file\_select"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/019.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/019.png)

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/020.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/020.png)

# Startup Project
Set "file\_select" as startup project

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/021.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/021.png)

# Properties of the "file\_select" Project
Modify properties of the "file\_select" project.

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/022.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/022.png)

Configuration: All Configurations

## Tab: Toolchain, Symbols
`Toolchain->All Configurations->AVR/GNU C Compiler->Symbols, Add Symbol`

"F\_CPU=8000000UL" (or any other value that fits to your target device)

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/023.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/023.png)

## Tab: Toolchain, Compiler Optimization
`Toolchain->All Configurations->AVR/GNU C Compiler->Optimization`
  * Optimization Level: Optimize for size
  * Other optimization flags: -fdata-sections
  * Enable "Prepare functions for garbage collection"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/024.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/024.png)

## Tab: Toolchain, Compiler Directories
`Toolchain->All Configurations->AVR/GNU C Compiler->Directories`

Add relative include path: "..\..m2u8"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/025.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/025.png)

## Tab: Toolchain, Linker Optimization
`Toolchain->All Configurations->AVR/GNU Linker->Optimization`

Enable "Garbage collect unused sections"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/026.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/026.png)

## Tab: Toolchain, Linker Libraries
`Toolchain->All Configurations->AVR/GNU Linker->Libraries`

Add Library "m2u8"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/027.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/027.png)

## Tab: Toolchain, Library Path
`Toolchain->All Configurations->AVR/GNU Linker->Libraries`

Add Library search path (relative) "..\..m2u8\Debug"

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/028.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/028.png)

# Build
![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/030.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/030.png)

Output result:

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/031.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/031.png)

The result (elf and hex files) are aviable in the "Output Files" Folder of the Solution Explorer:

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/032.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/032.png)

# Flash

Connect your programmer (here: AVRISP mkII)

## Device Programming

Call `Tools->Device Programming`

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/033.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/033.png)

Press Apply Button, Read the device Id. Ensure that the device Id matches the selected Device.

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/037.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/037.png)

Select the production file.

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/038.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/038.png)

Enable "Flash" and select "Program":

![http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/039.png](http://wiki.m2tklib.googlecode.com/hg/pic/atmel_studio_6/039.png)

# Target System
![http://wiki.m2tklib.googlecode.com/hg/pic/avr_file_select.jpg](http://wiki.m2tklib.googlecode.com/hg/pic/avr_file_select.jpg)

  * DOGM132 Display
  * ATmega328 with 8 MHz
  * 2xAA power supply