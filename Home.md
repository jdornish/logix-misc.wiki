# Logix Misc

## SNMP Parser

This is a collection of AOIs that form an SNMP communications platform for Allen Bradley Logix processors using raw sockets.  Note: currently supports SNMP v1 only, and GetResponse poll type.  Supports the following response types: Int32 02h (DINT), Counter 42h (DINT), Octet String 04h (String)

### AOIs
* SLO_SNMP_Packet_Build - This AOI builds SNMP packets from the SLO_SNMP_Request_Data UDT.
* SLO_SNMP_Packet_Parse - This AOI parses SNMP response packets.

### UDTs
* SLO_SNMP_Connection_Data
* SLO_SNMP_Request_Data
* SLO_SNMP_Response_Data
* SLO_Socket_CreateParams
* SLO_Socket_ReadParams
* SLO_Socket_ReadResponse
* SLO_Socket_SockAddr
* SLO_Socket_WriteParams

### Sample: EatonUPS
EatonUPS is a complete sample Logix program containing all the AOIs, tags, and logic to communicate with an Eaton UPS via SNMP.  Configure the SNMP_Input_Data controller tag array members with a correct IP address of the SNMP target device.

To modify EatonUPS to read other SNMP devices, change the IP address, Community String, and OID of each array member to the desired OID.  Modify the SNMPPacketParse routine as necessary.