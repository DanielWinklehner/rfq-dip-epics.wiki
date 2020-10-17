Tested on Ubuntu 18.04, Kernel 5.4, EPICS Base 3.15.8

An install script can be found in the repo.

## Prerequisites:
* GCC > 4.1
* make > 3.82
* perl > 5.26.1
* git
* libreadline-dev

## EPICS Base
1. Obtain EPICS Base 3.15.8. We will be installing it in the folder `/opt/EPICS`. I would recommend changing the permissions of this folder so you the user can modify it. After these commands, there would be `base-3.15.8` folder created, with all the EPICS command-line tools built.
```bash
$ mkdir -p /opt/EPICS && cd /opt/EPICS
$ wget https://epics-controls.org/download/base/base-3.15.8.tar.gz
$ tar -xf base-3.15.8.tar.gz
$ cd base-3.15.8
$ make -j8
```

2. Add the following environment variables to `${HOME}/.bashrc`:
```bash
export EPICS_BASE=/opt/EPICS/base-3.15.8
export EPICS_HOST_ARCH=$(${EPICS_BASE}/startup/EpicsHostArch)
export PATH=${EPICS_BASE}/bin/${EPICS_HOST_ARCH}:${PATH}
```

3. Update `${HOME}/.bashrc` with:
```bash
source ${HOME}/.bashrc
```

## EPICS Modules - Asyn
1. We will create the EPICS module in the `${EPICS_BASE}/../support` folder
```bash
$ mkdir -p ${EPICS_BASE}/../support && cd ${EPICS_BASE}/../support
$ git clone https://github.com/epics-modules/asyn.git
$ cd asyn
```

2. Create a file in `asyn/configure` called `RELEASE.local`: `vim ${EPICS_BASE}/../support/asyn/configure/RELEASE.local` and add the lines:
```
EPICS_BASE=/opt/EPICS/base-3.15.8
SUPPORT=$(EPICS_BASE)/../support
undefine IPAC
undefine SNCSEQ
```

3. Run make in the `asyn` folder.
```bash
$ cd ${EPICS_BASE}/../support/asyn && make -j8
```

## EPICS Modules - StreamDevice
1. We will create the EPICS module in the `${EPICS_BASE}/../support` folder
```bash
$ mkdir -p ${EPICS_BASE}/../support && cd ${EPICS_BASE}/../support
$ git clone https://github.com/paulscherrerinstitute/StreamDevice.git
$ cd StreamDevice
```

2. Create a file in `StreamDevice/configure` called `RELEASE.local`: `vim ${EPICS_BASE}/../support/StreamDevice/configure/RELEASE.local` and add the lines:
```
EPICS_BASE=/opt/EPICS/base-3.15.8
ASYN=$(EPICS_BASE)/../support/asyn
undefine CALC
undefine PCRE
```

3. Run make in the `asyn` folder.
```bash
$ cd ${EPICS_BASE}/../support/asyn && make -j8
```

## EPICS IOC
1. We will create the EPICS IOC in the `${EPICS_BASE}/../IOCs` folder. Create an IOC folder. We will name ours sampleIOC.
```bash
$ mkdir -p ${EPICS_BASE}/../IOCs && cd ${EPICS_BASE}/../IOCs
$ mkdir -p sampleIOC && cd sampleIOC
```

2. Setup the IOC structure using EPICS tools.
```bash
$ makeBaseApp.pl -t example sampleIOC
$ makeBaseApp.pl -i -t example sampleIOC
```

3. Create a file in `sampleIOC/configure` called `RELEASE.local`: `vim configure/RELEASE.local` and add the lines:
```
SUPPORT=$(EPICS_BASE)/../support
ASYN=$(SUPPORT)/asyn
STREAM=$(SUPPORT)/StreamDevice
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

5. Add these lines to `sampleIOC/sampleIOCApp/src/xxxSupport.dbd`:
```
include "stream.dbd"
include "asyn.dbd"
registrar(drvAsynIPPortRegisterCommands)
registrar(drvAsynSerialPortRegisterCommands)
registrar(vxi11RegisterCommands)
```

6. Create the relevant Db files in `sampleIOC/sampleIOCApp/Db` folder and edit the Makefile in folder: `vim sampleIOCApp/Db/Makefile` and add the lines:
```
DB += testArduino.db
DB += testArduino.proto
```
(Also comment out any of the predefined DB examples)

7. Make the project.
```bash
$ cd ${EPICS_BASE}/../IOCs/sampleIOC && make -j8
```

8. Edit `st.cmd` in `sampleIOC/iocBoot/iocsampleIOC` and add the lines to the specific line number:
* Line 7: `epicsEnvSet("STREAM_PROTOCOL_PATH","$(TOP)/db")`
* Line 17:
```
drvAsynSerialPortConfigure("AVR1","/dev/ttyACM0",0,0,0)
asynSetOption("AVR1",-1,"baud","19200")
asynSetOption("AVR1",-1,"bits","8")
asynSetOption("AVR1",-1,"parity","even")
asynSetOption("AVR1",-1,"stop","1")
asynSetOption("AVR1",-1,"clocal","Y")
asynSetOption("AVR1",-1,"crtscts","N")
dbLoadRecords("db/testArduino.db","PORT='AVR1'")
```

9. Make `st.cmd` executable and run it.
```bash
$ chmod +x st.cmd
$ ./st.cmd
```

The IOC is now running. Stop it by typing `exit`. List PVs with `dbl`.