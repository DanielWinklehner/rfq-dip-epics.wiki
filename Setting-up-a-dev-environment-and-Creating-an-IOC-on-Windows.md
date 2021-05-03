Tested with:
- Windows 10 v1909, EPICS Base 3.15.8
- Windows 7 Enterprise, EPICS Base 3.15.8

## Prerequisites:
* strawberryperl (for make, perl, gcc)
* git
* vcredist140

(Note: All shell commands are in a single `cmd.exe` instance)

Strawberryperl provides `gmake.exe`, in the default download directory: `C:\Strawberry`, but you can copy the file and rename the copy to `make.exe`.
```bat
$ cd C:\Strawberry\c\bin
$ copy gmake.exe make.exe
```

## EPICS Base
1. Ensure that gcc, make, and perl are in PATH. Secondly, make sure to set either the environment variable `EPICS_HOST_ARCH` to either `win32-x86-mingw` or `windows-x64-mingw`. These can be edited by running:
```bat
$ rundll32 sysdm.cpl,EditEnvironmentVariables
```

2. Obtain EPICS Base 3.15.8. We will be installing it in the folder `C:\EPICS`.
```bat
$ mkdir C:\EPICS && cd C:\EPICS
$ curl -O -J https://epics-controls.org/download/base/base-3.15.8.tar.gz
$ tar -xf base-3.15.8.tar.gz
$ cd base-3.15.8
$ make -j8
```

3. Add the bin folder from EPICS, ie. `C:\EPICS\base-3.15.8\bin\windows-x64` to the system PATH as well.

4. Refresh environment variables by closing and reopening the command prompt.

## EPICS Modules - Asyn
1. We will create the EPICS module in the `C:\EPICS\support` folder
```bat
$ mkdir C:\EPICS\support & cd C:\EPICS\support
$ git clone https://github.com/epics-modules/asyn.git
$ cd asyn
```

2. Create a file in `asyn/configure` called `RELEASE.local` and add the lines:
```
EPICS_BASE=C:/EPICS/base-3.15.8
SUPPORT=$(EPICS_BASE)/../support
undefine IPAC
SNCSEQ=$(SUPPORT)/seq-2.2.7
```

3. Run make in the asyn folder.
```bat
$ cd C:\EPICS\support\asyn && make -j8
```

## EPICS Modules - StreamDevice
1. We will create the EPICS module in the `C:\EPICS\support` folder
```bat
$ mkdir C:\EPICS\support & cd C:\EPICS\support
$ git clone https://github.com/paulscherrerinstitute/StreamDevice.git
$ cd StreamDevice
```
2. Create a file in `StreamDevice/configure` called `RELEASE.local` and add the lines:
```
EPICS_BASE=C:/EPICS/base-3.15.8
ASYN=$(EPICS_BASE)/../support/asyn
undefine CALC
undefine PCRE
```
3. Run make in the `StreamDevice` folder.
```bash
$ cd C:\EPICS\support\StreamDevice && make -j8
```

## EPICS Modules - Sequencer
1. First, download the latest stable versions of re2c, then sequencer.
2. Move the sequencer EPICS module folder into the `C:\EPICS\support` folder.
3. Create a file in `StreamDevice/configure` called `RELEASE.local` and add the lines:
```
EPICS_BASE=C:/EPICS/base-3.15.8
```
4. Run make in the `seq-2.2.7` folder.
```bash
$ cd C:\EPICS\support\seq-2.2.7 && make -j8
```

## EPICS IOC
1. We will create the EPICS IOC in the `C:\EPICS\IOCs` folder. Create an IOC folder. We will name ours sampleIOC.
```bat
$ mkdir C:\EPICS\IOCs & cd C:\EPICS\IOCs
$ mkdir sampleIOC & cd sampleIOC
```

2. Setup the IOC structure using EPICS tools.
```bat
$ makeBaseApp.pl -t example sampleIOC
$ makeBaseApp.pl -i -t example sampleIOC
```
When prompted which application to boot, just return. Then make the project.
```bat
$ cd C:\EPICS\IOCs\sampleIOC && make -j8
```

3. Create a file in `sampleIOC/configure` called `RELEASE.local` and add the lines:
```
SUPPORT=$(EPICS_BASE)/../support
ASYN=$(SUPPORT)/asyn
STREAM=$(SUPPORT)/StreamDevice
SNCSEQ=$(SUPPORT)/seq-2.7.7
```

4. Add these lines to `sampleIOC/sampleIOCApp/src/Makefile`
```
sampleIOC_DBD += asyn.dbd
sampleIOC_DBD += stream.dbd
sampleIOC_DBD += drvAsynIPPort.dbd
sampleIOC_DBD += drvAsynSerialPort.dbd
sampleIOC_LIBS += stream
sampleIOC_LIBS += asyn
```
Also check lines 55 through 71 to edit information about your sequencer, if necessary.

5. Add these lines to `sampleIOC/sampleIOCApp/src/xxxSupport.dbd`:
```
include "stream.dbd"
include "asyn.dbd"
registrar(drvAsynIPPortRegisterCommands)
registrar(drvAsynSerialPortRegisterCommands)
registrar(vxi11RegisterCommands)
```

6. Make the project again.
```bat
$ cd C:\EPICS\IOCs\sampleIOC && make distclean
$ make -j8
```

7. Create the relevant Db files in `sampleIOC/sampleIOCApp/Db` folder. Then edit the Makefile in folder: `vim sampleIOCApp/Db/Makefile` and add the lines:
```
DB += testArduino.db
DB += testArduino.proto
```
(Also comment out any of the predefined DB examples)

8. Make the project.
```bat
$ cd C:\EPICS\IOCs\sampleIOC && make -j8
```

9. Edit `st.cmd` in `sampleIOC/iocBoot/iocsampleIOC` and add the lines to the specific line number:
* Line 7: `epicsEnvSet("STREAM_PROTOCOL_PATH","$(TOP)/db")`
* Line 17:
```
drvAsynSerialPortConfigure("AVR3","COM3")
asynSetOption("AVR3",-1,"baud","19200")
asynSetOption("AVR3",-1,"bits","8")
asynSetOption("AVR3",-1,"parity","even")
asynSetOption("AVR3",-1,"stop","1")
asynSetOption("AVR3",-1,"clocal","Y")
asynSetOption("AVR3",-1,"crtscts","N")
dbLoadRecords("db/testArduino.db","PORT='AVR3'")
```

10. Run the IOC with:
```bat
$ cd C:\EPICS\IOCs\sampleIOC\iocBoot\iocsampleIOC
$ .\dllPath.bat
$ ..\..\bin\windows-x64\sampleIOC.exe st.cmd
```

The IOC is now running. Stop it by typing `exit`. List PVs with `dbl`.