# CupCake 3000 - Demo PLC and HMI Project for Cinnamon

This is a sample project designed to explain the use of the Cinnamon Framework in more detail. 
It consists of a PLC project and an HMI project. A device library is also available for the PLC, which shows the structure and design ideas of device drivers.
Some may recall this, as we previously presented this project for demonstration purposes at the SPS expo in Nuremberg in 2025. 

## How to use

There are three TwinCAT projects within this folder. The DemoDevices is a library project that provides the neccesary function blocks for the device drivers. It is included in the CNM_CupcakeDemo PLC project as a referrenced library, so it can be opened either as stand alone library project with its own .sln or directly in the demo project. Make sure to activate and download the CupcakeDemo project and not the device library itself.

The CupCakeHmi project is a TE2000 HMI project. When it is opened a test server should automatically start. 

The best practice is to first open the CNM_CupcakeDemo project and download it to the PLC. The hmi project should be opened after the PLC was set to run, as the CNM extension for the server automatically reads the node structure from the PLC (works only with a running PLC as it uses ADS remote procedure calls). You can build it and use your default browser to view the HMI or you can use integrated LiveView from TwinCAT hmi, both works fine.

<img src="Images/HMI.jpg" width="800">

We have added some info pragmas to the PLC project for code parts that might be interesting to understand the mechanisms provided by Cinnamon. Just rebuild the project and check the infos in the Error List:

<img src="Images/InfoMessages.jpg" width="800">

You can jump directly to the code section by double clicking on the info message.

### Adjusting the controls mapping for the HMI
In the HMI directory is a folder named .engineering_servers. It contains configurations for the Cinnamon HMI Server Extension that are created during runtime.
There is a CnmNodeTemplateMap.json file which contains the HMI control for every node in the PLC.
I you want, you can go on and create your own Usercontrols in the HMI project and map them to the nodes. Usercontrol mappings start with a '*' followed by the relative path in the project, e.g.   `"ADS.PLC1.MAIN.station.supply.robotSensor": "*UserControls/Sensor"`.

The server extension then loads the given control when the correspondig node is selected in the tree view. You can check the existing Usercontrols to get examples.

## Requirements

- TwinCAT Package Manager Workloads:
    - TwinCAT Standard 4026.19
    - TwinCAT 3 HMI Engineering (TE2000) 14.8.1

The workloads need to be installed via the package manager. The uses libraries and nugets can be found in this repository. 

- Libraries used for the PLC projects:
    - CNM_AbstractObject 1.0.0.0
    - CNM ReturnTypes 1.0.0.0
    - CNM_CollectionInterfaces 0.1.1.0
    - CNM_Collections 0.1.1.0
    - CNM_CommandInterfaces 0.1.1.0
    - CNM_ConcreteMessages 0.1.1.0
    - CNM_CycleManager 0.1.1.0
    - CNM_OpModeHandling 0.1.1.0
    - CNM_OpModeHandlingInterfaces 0.1.1.0
    - CNM_ProductionMetricInterfaces 0.1.1.0
    - CNM_ProductionMetrics 0.1.1.0
    - CNM_RecipeHandling 0.1.1.0
    - CNM_CupCakeDevices 0.0.0.2
    - Tc2_Math 3.5.1.0
    - Tc2_Standard 3.4.5.0
    - Tc2_System 3.9.1.0

- For the HMI, the following Nuget packages are needed:
    - Ekvip.Cinnamon.HMI.ServerExtension 0.1.1
    - Ekvip.Cinnamon.HMI.UIControls 0.1.1
    - Beckhoff.TwinCAT.HMI.EventLogger 22.0.6955
    - Beckhoff.TwinCAT.HMI.BaseTemplate 14.3.154
    - Beckhoff.TwinCAT.HMI.Controls 14.3.154
    - Beckhoff.TwinCAT.HMI.Framework 14.3.178
    - Beckhoff.TwinCAT.HMI.Functions 14.3.154
    - Beckhoff.TwinCAT.HMI.Server.Engineering 22.0.6955


## What is the Cupcake Factory? 

The Cupcake Factory is a training simulation developed by ekvip based on Unity. It consists of a series of simple automation tasks, such as parts handling, processes like baking or glazing, and simple vision evaluation.
The simulation communicates with the PLC via ADS, so there is no hardware configuration.

The Cupcake Factory consists of five functional groups:
- The supply unit
    - procures cupcake blanks on a tablet with a flying saucer
    - a handling portal transports the blanks to the baking unit

    <img src="Images/01_supply.png" width="600">
    <img src="Images/02_portalo_backing.png" width="600">
- The baking unit
    - a flying saucer transports the cupcakes to the oven, where they are baked
    - after baking, they are picked up by another handling unit that transports them to the glazing unit

    <img src="Images/03_bake_le_cake.png" width="600">

- The glazing unit
    - consists of a rotary table with four positions: loading, glazing, sprinkling with toppings, and unloading
    - for loading, the cupcakes are placed on the loading position by the baking handling
    - for unloading, they are pushed from the rotary table onto the conveyor of the queue unit by a pusher cylinder

    <img src="Images/04_toppings.png" width="600">

- The queue unit
    - consists of a buffer section on a conveyor equipped with a stopper and light barriers
    - separates the cupcakes and sends them to the distribution unit
- The distribution unit
    - takes an image of the cupcake and sends image data and size to the PLC
    - depending on the detected cupcake type, the cupcakes branch from the main conveyor to one the three side conveyors, where the cupcakes are either:
        - eaten by a crocodile (croco one and croco two, the tablet returns back to the main conveyor) or 
        - catapulted away together with the tablet
    -  branching is done by lift-transfer-units 

    <img src="Images/05_queue_distribute.png" width="600">

