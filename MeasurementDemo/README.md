# Cinnamon TcHMI Measurements demo

This is a very simple application that demonstrates how the Cinnamon production metrics work in conjunction with the Cinnamon HMI Server Extension.  

## How to use
Clone, build and run the PLC-Demo project.
Don't forget to set the ADS Runtime in the HMI configuration,

Configure the extension:
  * Under *databaseProviderName* enter `Sqlite`
  * Under *connectionString* enter `Data Source=C:\somePath\yourDbFile.db` The .db file can be found in repository folder for this project.
  * Under *Path of the HMI FB* enter the symbol path of the HMI Function Block in your PLC project. Can be left empty for PLC-Demo project.

