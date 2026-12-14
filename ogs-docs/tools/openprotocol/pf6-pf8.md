---
name: Atlas Copco Powerfocus 4000/6000/8 controllers and tools
title: Atlas Copco Powerfocus 4000/6000/8 controllers and tools
tags:
    - tool
    - tightening
    - openprotocol


---

# Atlas Copco Powerfocus 6/8 controllers and tools

<img style={{float: 'right', margin: '0 0 1rem 1rem'}} width="300" src={require('./resources/ac-pf8.png').default} alt="PF8 tightening controller" />
The [Atlas Copco Powerfocus 4000/6000/8 controllers and tools](https://www.atlascopco.com/de-de/itba/products/assembly-solutions/electric-assembly-systems/power-focus-8) are a controller platform for all your assembly needs. Using Virtual Stations, multiple tools can be operated from one single controller with different tightening settings. The perfect solution for your smart integrated assembly operation.
They use the [OpenProtocol](../README.md) communication protocol to communicate with the heOGS software. They also support traceability data and curve output through OpenProtocol (if a license is installed).

<!-- ![Nexo2 cordless nutrunner](resources/nexo2.jpg) -->

## Installation and configuration

### OGS project configuration

For generic information about how to configure OGS with OpenProtocol tools, see  [OpenProtocol documentation](../README.md).

### Tool registration and configuration

To use any OpenProtocol tools, the `OPConn.dll` module must be enabled in the `station.ini` configuration file under the `[TOOL_DLL]` section.

``` ini
[TOOL_DLL]
OPConn.dll=1

```

The PowerFocus controllers (and also the ITB tools with integrated controller) are identified by specifying the tool type `PF6000` in the `[OPENPROTO]` section of `station.ini`. 

A typical configuration of the `[OPENPROTO]` section looks like the following :

``` ini
[OPENPROTO]
; Channel/Tool 1 parameters
CHANNEL_01=10.10.2.184
CHANNEL_01_PORT=4545
CHANNEL_01_TYPE=PF6000
; Enable time synchronization 
CHANNEL_01_CHECK_TIME_ENABLED=1
; Force CCW switch selection for rework/loosen
CHANNEL_01_CCW_ACK=1
; Enable cyclic enable check
CHANNEL_01_CHECK_EXT_COND=1
; To enable curve transmission, set to 1:
; NOTE: requires a license!
CHANNEL_01_CURVE_REQUEST=0
```

The typical parameters are (for more details about the possible parameters, see [OpenProtocol documentation](../README.md)):

- `CHANNEL_<channel>`: Define the IP address used to communicate with the tool.
- `CHANNEL_<channel>_TYPE`: Defines the OpenProtocol communication variant, **must** be set to `PF6000`.
- `CHANNEL_<channel>_PORT`: (optional) Define the TCP port number used for OpenProtocol(typically 4545).
- `CHANNEL_<channel>_CHECK_TIME_ENABLED`: (recommended) If set to a nonzero value, then the tools internal time is synchronized with the OGS date and time.
- `CHANNEL_<channel>_CCW_ACK`: (optional) If set to a nonzero value, then the CCWSel switch is monitored for
the correct position - i.e. if OGS expects loosen, the switch must be set to the CCW position.
- `CHANNEL_<channel>_CURVE_REQUEST`: Set to 1 to enable curve transmission over OpenProtocol, set to 0 to disable. Set to 1, if you need the curve data in OGS (e.g. for display or dynamic curve analysis with LUA scripting). Disable (set to zero), if you don't need it (for performance reasons or if you don't have a license).

### Tool data output {#tool-data-http-output}

See [Tool data http output](#tool-data-http-output) for more information about how to configure the tools built-in data output drivers.

## Tool configuration

### Firmware version

Please contact [AtlasCopco](https://www.atlascopco.com) for information about current firmware versions - it is recommended to use up-to-date firmware for compatibility, performance and security!

### Configuration

See [PF600 manual](https://www.atlascopco.com/content/dam/atlas-copco/local-countries/germany/documents/Taschenbuch%20Power%20Focus%206000.pdf) for details about how to configure the tightening controller and enable OpenProtocol.

Basically you have to create a "source", then setup a "virtual station" with your tool and the source. Enable OpenProtocol for the "virtual station", so OGS can talk to the tool using the PF6/PF8 controller.

#### Setup a Source

The "Source" defines how to select a PSet in the tool. OGS requires a 1:1 mapping of the "Identifier number" (which is the OpenProtocol PSet number you define in the OGS workflow editor) and the activated PSet in the tool. To configure, select `Sources` from the main menu of the controller. This will show the "Sources" screen as shown below:

![PowerFocus Sources view](resources/ac-pf-sources.png)

Select "Tightening" now (OGS controls each rundown individually, it does not use batches). If there is not yet an entry in the sources list, click the `+` icon to add one. Then click the little arrow `>` next to the name to show the parmeters (right hand side in the screenshot above).

In the source parameters view, add the PSets to the list by clicking the bottom `+` button. Make sure to use a 1:1 mapping between the `Identifier number` column and the `Activates` column (which lists the Pset).

#### Setup a virtual station

Most other parameters are configured through the `Virtual Station` - mainly assign a tool and the source (see above) and enable the OpenProtocol communication. To access the `Virtual Station` configuration, click `Virtual Station` in the controller main menu. This will then show the virtual stations list as shown below:

![PowerFocus Virutal Station view](resources/ac-pf-virtual-station.png)

You must configure the following:

- In the `Licenses` section, selet the `Process Control` (or higher) license for the virtual station type
- In the `Tool` section, select the tool you want to use for this virtual station. For (wireless) tools, connect and configure them through the `Tools` main menu first.
- In the `Task` section, change the task and select the `Source` you defined before.
- In the `Protocols` section, select the `OpenProtocol` entry and set the parameters as outlined. Make a note of the `Server Port` setting, as this is needed in `station.ini`

### PSet configuration notes

The PowerFocus controllers support different loosen modes for a PSet:

- no loosen
- integrated loosen (in the PSet you define the loosen parameters)
- loosen reference: in the PSet (multistep), you can reference another loosen PSet for loosening

Note, that loosening programs as defined above are tied to the CCW start. To loosen, the operator has to switch the ring to CCW, before he can run the loosen PSet.

With OGS, there is another option: OGS can select a different PSet for loosen. Here you have two options:

- Define a real loosen program in the controller (then this needs CCW for starting)
- Define a multistep tightening program with counterclockwise operation. This then allows using the CW start for loosening.

To select a different PSet for loosen with OGS, the [OpenProto] configuration for the tool **must** use `CHANNEL_<tool>_CCW_ACK=0`. 

Note, that it is recommended to set `CHANNEL_<tool>_CCW_ACK=1` in most cases, so loosen is only active when the CCW selector switch is set (so the operator does not unintentionally loosen).

<!--
## Data output configuration

To make the tools send out data and curves (`Traceability` data) to backend data management systems (like [CSP I-P.M.](https://www.csp-sw.com/quality-management-software-solutions/error-prevention-with-ipm/), [Sciemetric QualityWorX](https://www.sciemetric.com/data-intelligence/qualityworx-data-collection), [QualityR](https://www.haller-erne.de/qualityr-web/), etc.), the builtin data output interfaces can be used. 

To send data out to a central Sys3xxGateway/QualityR server, typically the following options are possible:

1. (preferred) Use the “Standard Nexo” data output with the http transfer option. 

```
By default this transmits all step data and tightening curves
```

2. Use the “Standard Nexo” data output with the http transfer option. 

```
By default this also transmits all step data and tightening curves, but sometimes causes troubles with the network infrastructure (firewall transversal,
transmission of plaintext passwords).
```

The “Standard Nexo” data output with http transfer is the preferred option, else
use “Standard Nexo” with FTP.

Data reported to Sys3xxGateway will use the following mapping by default:

- Nexo IP address => Default Sys3xxGateway station name
- Nexo channel name => if non-empty is used as Sys3xxGateway station name
- Nexo channel number => Sys3xxGateway channel number
- Tightening program name => Used as operation name (QWX)

To enable http data output, use Home => Data => Standard Nexo and configure as follows:

![alt text](resources/nexo2-http-output.png)

As the Nexo 2 http data output provides incorrect localtion information, make sure to configure the `Data` settings (click the button labeled `Data` in the header row) as follows (disable the location element): 

![alt text](resources/nexo2-http-data.png)

To minimize transmitted file sizes, go to the `Storage`settings (click the button labeled `Storage` in the header row) and set "json formatted output" to `No`: 

![alt text](resources/nexo2-http-storage.png)


## Nexo 1: Wifi notes

- Nexo 1 has issues, if roaming is enabled. Make sure to disable the "roaming" setting in the wifi configuration.
- Nexo 1 by default uses the insecure TKIP encryption for WPA2-PSK, make sure to switch to AES mode instead.
-->
