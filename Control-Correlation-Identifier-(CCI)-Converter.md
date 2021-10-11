The Control Correlation Identifier (CCI) provided by the DoD Cyber Exchange is in xml format and Heimdall2 utilizes json formatted files when converting different formats to Heimdall Data Format (HDF), therefore the U_CCI_List after being downloaded need to be converted from xml to json. To accomplish this process follow the instructions listed below.

The process to concert from xml to json is as follows:
 - Get the most recent version of the [U_CCI_List file](https://public.cyber.mil/stigs/cci/)
 - and run: ``yarn workspace @mitre/hdf-converters xml2json <Path/To/U_CCI_List.xml> <Path/To/U_CCI_List.json>``

