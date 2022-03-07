Adding a new serial device typically will require a new .proto and .db file in the IOC's Db folder (not db folder). As an example, consider the TDK power supply:

In a new .proto file, we define the commands that are used by the device, such as getting the voltage:
```
read_voltage {
    out "MV?";
    in "%f";
}
```
The read_voltage command will first output MV? and read in a float. For the format converters, use [this reference](https://paulscherrerinstitute.github.io/StreamDevice/formats.html).

In the .db file, we need to create a new record that will store this information. Naturally, this is an analog input (ai) record.
```
record(ai, "$(DEVICE):voltage:get") {  // PV
    field(DESC, "Get voltage of $(PORT):$(DEVICE)")  // Description
    field(DTYP, "stream")  // Stream device type
    field(INP, "@tdk.proto read_voltage $(PORT)")  // Input command
    field(SCAN, ".1 second")  // How frequently should this value be read
    field(EGU,  "V")  // Engineering Units
}
```
In this example, we specify `$(DEVICE):voltage:get` as the PV. `$(DEVICE)` is specified in the EPICS st.cmd file when instantiating the device. For a detailed documentation of the ai record, look [here](https://epics.anl.gov/base/R7-0/6-docs/aiRecord.html).

When compiling after adding a new device, add the following lines to the Makefile in the Db folder:
```
DB += tdk.db
DB += tdk.proto
```
Then, run `make` in the top directory. Now, to create an instance of this device type a few lines need to be added to the st.cmd file.
```
drvAsynSerialPortConfigure("TDK", "COM8")
asynSetOption("TDK",-1,"baud","19200")
asynSetOption("TDK",-1,"bits","8")
asynSetOption("TDK",-1,"parity","none")
asynSetOption("TDK",-1,"stop","1")
asynSetOption("TDK",-1,"clocal","Y")
asynSetOption("TDK",-1,"crtscts","N")
dbLoadRecords("db/tdk.db","PORT='TDK',DEVICE='tdk'")
```
Most of these lines are just the parameters for serial communication, usually only the baud and parity differ between devices. The first line specifies the name of your port in the first field, and the location of it in the second. In this case, the TDK power supply is connected to a USB port COM8. The port name is then used as the first argument of all the options, and when loading the record it must be specified with `PORT='TDK'`. The `DEVICE` flag is used to fill in the placeholder we put in the db file. Now, when EPICS is running, we simply read out the `tdk:voltage:get` PV to obtain the power supply voltage.