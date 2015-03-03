* [СОДЕРЖАНИЕ](/maxbelyanin/landap-dlink/wiki/Home)
  * [LANDAP](/maxbelyanin/landap-dlink/wiki/LANDAP)
    * [3. Functions](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions)
      * [3.1 Discovery](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#31-discovery)
      * [3.2 Set Basic Information](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#32-set-basic-information)
      * [3.3 User Verification](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#33-user-verification)
      * [3.4 Change Administrator’s ID and Password](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#34-change-administrators-id-and-password)
      * [3.5 Query Supported Optional Functions](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#35-query-supported-optional-functions)
      * [3.6 Get Network Advanced Information](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#36-get-network-advanced-information)
      * [3.7 Set Network Advanced Settings](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#37-set-network-advanced-settings)
      * [3.8 Get Wireless Information](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#38-get-wireless-information)
      * [3.9 Set Wireless Settings](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#39-set-wireless-settings)
      * [3.10 Reset Camera](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#310-reset-camera)
      * [3.11 Reset Camera to Factory Settings](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#311-reset-camera-to-factory-settings)
      * [3.12 Get System Date-time](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#312-get-system-date-time)
      * [3.13 Set System Date-time](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#313-set-system-date-time)
      * [3.14 Get Wireless Site-survey Information](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#314-get-wireless-site-survey-information)
      * [3.15 Get Simple Wireless Settings](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#315-get-simple-wireless-settings)
      * [3.16 Set Simple Wireless Settings](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#316-set-simple-wireless-settings)
      * [3.17 Initiate Wireless Site-survey](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#317-initiate-wireless-site-survey)
      * [3.18 Commit Settings](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#318-commit-settings)
      * [3.19 Start WPS procedure](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#319-start-wps-procedure)
      * [3.20 Polling WPS status](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#320-polling-wps-status)
      * [3.21 Get WPS PIN Code](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#321-get-wps-pin-code)
      * [3.22 Query Network Status](/maxbelyanin/landap-dlink/wiki/LANDAP-3.-Functions#322-query-network-status)

***

###3.1 Discovery
Search all devices(camera) in the same local network  
**[Request]**  
For all devices:

ID    |Seq\# |OP Code    |MAC         |IP      |Req Mode|PVer  |Body Length
------|------|-----------|------------|--------|--------|------|-----------
0xFDFD|      |0x00A1(161)|FFFFFFFFFFFF|00000000|0x0000  |0x0001|0x0000

Or specified device by mac address:

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A1(161)|Camera MAC address|Camera IP address|0x0000  |0x0001|0x0000

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A1(161)|Camera MAC address|Camera IP address|        |0x0001|0x0138 (312)
      |

###3.2 Set Basic Information
###3.3 User Verification
###3.4 Change Administrator’s ID and Password
###3.5 Query Supported Optional Functions
###3.6 Get Network Advanced Information
###3.7 Set Network Advanced Settings
###3.8 Get Wireless Information
###3.9 Set Wireless Settings
###3.10 Reset Camera
###3.11 Reset Camera to Factory Settings
###3.12 Get System Date-time
###3.13 Set System Date-time
###3.14 Get Wireless Site-survey Information
###3.15 Get Simple Wireless Settings
###3.16 Set Simple Wireless Settings
###3.17 Initiate Wireless Site-survey
###3.18 Commit Settings
###3.19 Start WPS procedure
###3.20 Polling WPS status
###3.21 Get WPS PIN Code
###3.22 Query Network Status