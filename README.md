These examples are from the TwinCAT 3 training course provided by [Jakob Sagatowski](https://github.com/sagatowski) on YouTube : [PLC Programming using TwinCAT 3](https://www.youtube.com/playlist?list=PLimaF0nZKYHz3I3kFP4myaAYjmYk1SowO)

Some Notes:
1.  When using the [Modbus Slave](https://www.modbustools.com/download.html), under Setup/Slave Definition, you need "function: 01 Coil Status" for the READ and "function: 03 Holding Register (4x)" for the WRITE.
2.  To confirm that the READ / WRITE requests are being received by the Modbus Slave simulator, use [WireShark](https://www.wireshark.org/download.html) with the filter tcp.port==502 (or update the port number if not using the default modbus simulator port.)  Alternatively, the modbus sim does have a less verbose communication traffic monitor.
3.  
