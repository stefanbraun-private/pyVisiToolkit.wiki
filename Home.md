Welcome to the pyVisiToolkit wiki!

# pyVisiToolkit applications
## DMS_Controlfunction (=>NEW!):
Python as external DMS controlfunction (Leitfunktion): evaluates given Python expressions when monitored DMS datapoints have changed, then writes results back into DMS.
First program which uses the new in pyVisiToolkit implemented "ProMoS DMS JSON Data Exchange"(c); reading, writing and monitoring DMS datapoints via WebSocket. :-D
## BMO_tie_point
Copy a BMO (VLO) from Grafikeditor into clipboard and get a table with useful information about it's PAR_IN, PAR_DATA and PAR_OUT parameters.
## Generate_BMO_Link_Graph
Exports a GV-file with all links between the BMOs of the currently active project. Needs "Graphviz" for rendering the network graph as SVG-file.
## DMS_Value_Changer
Retrieves all current values of a given list of DMS keys. In combination with Excel an efficient way for changing many different DMS-values. It generates DMS-exportfiles before and after writing for simple reverse DMS-changes.
## PSC_file_selector
Enables opening PSC files in Grafikeditor by doubleclick in a directory browser. Uses Regex filter for filenames and Regex fulltext-search. Context menu allows open a file in Windows Explorer, Notepad++ and copying filename to clipboard.
## Search_BMO_Instances
Listing tool for searching in currently running DMS for all instances of a specific BMO. It has filter possibilities as Regex in DMS-key and it's NAME attribute.
## Renumber_tool
Automation of renumbering of absolute flag-/register-/datablock-addresses in currently running project. Then you have to generate code with PET as usual.
# miscellaneous applications
## TCP_Relay
A TCP relay between TCP client application and TCP server daemon for debugging of cleartext TCP connections. Useful e.g. for SMTP-AUTH or other problems when setting up MALM eMail.

# Notepad++ extensions
## scripts for Plugin "Python Script"
### extractDMS_PLC-IOs_fromOpenedDMS
### generate_SAIA-Code-Flowchart

## syntax highlighting ("User Defined Language")
### SBC PG5(c) Instruction List file
### ProMos NT(c)/Visi.Plus(c) PSC graphic file
### ProMoS NT(c)/ViSi.Plus(c) BacDriver.cfg
### ProMoS NT(c)/ViSi.Plus(c) PCDDriver LOG-Files