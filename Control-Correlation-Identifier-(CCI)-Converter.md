The Control Correlation Identifier (CCI) provided by the [DoD Cyber Exchange](https://public.cyber.mil/stigs/cci/) is in xml format and the converters make use of a json format. 

The process to concert from xml to json is as follows:
 - Get the most recent version of the U_CCI_List file
 - and run: ``yarn workspace @mitre/hdf-converters xml2json <Path/To/U_CCI_List.xml> <Path/To/U_CCI_List.json>``

