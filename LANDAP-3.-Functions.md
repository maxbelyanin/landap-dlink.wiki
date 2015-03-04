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
0xFDFD|      |0x00A1(161)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0000

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A1(161)|Camera MAC address|Camera IP address|        |0x0001|0x0138 (312)
**Device_Information**|

Ret code: 0->OK, else Error code

**Device_Information:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description|Default value
------------------------|----------|-------------------|------------|-----------|-------------
Brand Name              |BF_TEXT   |64|Null-terminated string|The brand of the product. Max length is 63.
The actual length should depend on camera|
Product Name (OEM Name) |BF_TEXT   |64|Null-terminated string|The full name of the product. Max length is 63. The actual length should depend on camera.|*
Model Name              |BF_TEXT   |32|Null-terminated string|The product number|*
Version                 |BF_TEXT   |32|Null-terminated string|The version of firmware|
Product Type            |BF_BINARY |2 |**0:** Reserved; **1:** Camera server; **2:** Video server (1port); **3:** Video server (4port); **4:** Reserved|The product type|*
Product HW Specification|BF_BINARY |4 |**Bit00:** wireless; **Bit01:** Trigger In; **Bit02:** Trigger Out; **Bit03:** Pan-Tilt; **Bit04:** Zoom lens; **Bit05:** reserved|The H/W spec. of the product|*
MAC Address             |BF_BINARY |6 | |The MAC address of camera|0
Camera Name             |BF_TEXT   |64|Null-terminated string|Max length is 63. The actual length should depend on camera.|
Camera IP               |BF_BINARY |4 | | |0
Web Port Number         |BF_BINARY |2 | |The port number of web service of camera|0
Reserved                |BF_BINARY |1 | |reserved|0
Specify Customized DNS  |BF_BINARY |1 |**0:** Normal or DNS is given by DHCP server when DHCP enabled; **1:** DNS is specified by user define| |To indicate that Primary DNS and Secondary DNS is assigned by user‟s setting. This value is valid only when DHCP enabled|0
Subnet Mask             |BF_BINARY |4 | |The subnet mask|0
Default Gateway         |BF_BINARY |4 | |The default gateway|0
Primary DNS             |BF_BINARY |4 | |The primary DNS|0
Secondary DNS           |BF_BINARY |4 | |The secondary DNS|0
DHCP                    |BF_BINARY |1 |**0:** disable; **1:** enabled|Camera enabling DHCP|0
Date-time               |BF_TEXT   |16|Null-terminated string|The real length is 14. Format: YYYYMMDDHHmmss|
Time-zone               |BF_BINARY |2 | |**If** the value < 256 (Time-zone id format), The low byte: time-zone id: please refer to Table 1; The high byte: 0. **Else** (hour differential with GMT format),The low byte: 0; The high byte: the differential hour with GMT, for example: (+1: 0x1; +2: 0x2; -1: 0xFF; -2: 0xFE)|0
Daylight Saving Time    |BF_BINARY |1 |**0:** Disable; **1:** Enable; **0xFF:** Not support| |0

* - The default value for these fields depends on product specification.  
**Table 1.** Time-zone value list

ID  |Time-zone
----|---------
2 |(GMT-12:00) International Date Line West
1 |(GMT-11:00) Midway Island, Samoa
3 |(GMT-10:00) Hawaii
4 |(GMT-09:00) Alaska
5 |(GMT-08:00) Pacific Time (US & Canada)
6 |(GMT-08:00) Tijuana, Baja California
7 |(GMT-07:00) Chihuahua, La Paz, Mazatlan
8 |(GMT-07:00) Mountain Time (US & Canada)
9 |(GMT-07:00) Arizona
10|(GMT-06:00) Central America
11|(GMT-06:00) Guadalajara, Mexico City, Monterrey
12|(GMT-06:00) Saskatchewan
13|(GMT-06:00) Central Time (US & Canada)
14|(GMT-05:00) Bogota, Lima, Quito, Rio Branco
15|(GMT-05:00) Eastern Time (US & Canada)
16|(GMT-05:00) Indiana (East)
17|(GMT-04:00) Caracas, La Paz
18|(GMT-04:00) Atlantic Time (Canada)
19|(GMT-04:00) Santiago
20|(GMT-04:00) Manaus
21|(GMT-03:30) Newfoundland
22|(GMT-03:00) Buenos Aires, Georgetown
23|(GMT-03:00) Brasilia
24|(GMT-03:00) Greenland
25|(GMT-03:00) Montevideo
26|(GMT-02:00) Mid-Atlantic
27|(GMT-01:00) Azores
28|(GMT-01:00) Cape Verde Is.
29|(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London
30|(GMT) Casablanca, Monrovia, Reykjavik
31|(GMT+01:00) Belgrade, Bratislava, Budapest, Ljubljana, Prague
32|(GMT+01:00) West Central Africa
33|(GMT+01:00) Sarajevo, Skopje, Warsaw, Zagreb
34|(GMT+01:00) Brussels, Copenhagen, Madrid, Paris
35|(GMT+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna
36|(GMT+02:00) Helsinki, Kyiv, Riga, Sofia, Tallinn, Vilnius
37|(GMT+02:00) Athens, Bucharest, Istanbul
38|(GMT+02:00) Beirut
39|(GMT+02:00) Harare, Pretoria
40|(GMT+02:00) Cairo
41|(GMT+02:00) Minsk
42|(GMT+02:00) Amman
43|(GMT+02:00) Windhoek
44|(GMT+02:00) Jerusalem
45|(GMT+03:00) Baghdad
46|(GMT+03:00) Moscow, St. Petersburg, Volgograd
47|(GMT+03:00) Tbilisi
48|(GMT+03:00) Nairobi
49|(GMT+03:00) Kuwait, Riyadh
50|(GMT+03:30) Tehran
51|(GMT+04:00) Baku
52|(GMT+04:00) Abu Dhabi, Muscat
53|(GMT+04:00) Yerevan
54|(GMT+04:30) Kabul
55|(GMT+05:00) Ekaterinburg
56|(GMT+05:00) Islamabad, Karachi, Tashkent
57|(GMT+05:30) Chennai, Kolkata, Mumbai, New Delhi
58|(GMT+05:30) Sri Jayawardenepura
59|(GMT+05:45) Kathmandu
60|(GMT+06:00) Astana, Dhaka
61|(GMT+06:00) Almaty, Novosibirsk
62|(GMT+06:30) Yangon (Rangoon)
63|(GMT+07:00) Krasnoyarsk
64|(GMT+07:00) Bangkok, Hanoi, Jakarta
65|(GMT+08:00) Beijing, Chongqing, Hong Kong, Urumqi
66|(GMT+08:00) Taipei
67|(GMT+08:00) Irkutsk, Ulaan Bataar
68|(GMT+08:00) Perth
69|(GMT+08:00) Kuala Lumpur, Singapore
70|(GMT+09:00) Yakutsk
71|(GMT+09:00) Osaka, Sapporo, Tokyo
72|(GMT+09:00) Seoul
73|(GMT+09:30) Adelaide
74|(GMT+09:30) Darwin
75|(GMT+10:00) Hobart
76|(GMT+10:00) Brisbane
77|(GMT+10:00) Vladivostok
78|(GMT+10:00) Canberra, Melbourne, Sydney
79|(GMT+10:00) Guam, Port Moresby
80|(GMT+11:00) Magadan, Solomon Is., New Caledonia
81|(GMT+12:00) Fiji, Kamchatka, Marshall Is.
82|(GMT+12:00) Auckland, Wellington
83|(GMT+13:00) Nuku'alofa

###3.2 Set Basic Information
**[Request]**  

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A2(162)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x00D9 (217)
**Authentication**|**Set_Basic_Settings**|

**Set_Basic_Settings:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description
------------------------|----------|-------------------|------------|-----------
Camera Name             |BF_TEXT   |64|Null-terminated string|Max length is 63. The actual length should depend on camera.
Camera IP               |BF_BINARY |4 | |IP camera of camera
Web Port Number         |BF_BINARY |2 | |Port number of camera web server
Reserved                |BF_BINARY |1 | |reserved
Specify Customized DNS  |BF_BINARY |1 |**0:** Normal or DNS is given by DHCP server when DHCP enabled; **1:** DNS is specified by user define| |To indicate that Primary DNS and Secondary DNS is assigned by user‟s setting. This value is valid only when DHCP enabled
Subnet Mask             |BF_BINARY |4 | |The subnet mask
Default Gateway         |BF_BINARY |4 | |The default gateway
Primary DNS             |BF_BINARY |4 | |The primary DNS
Secondary DNS           |BF_BINARY |4 | |The secondary DNS
DHCP                    |BF_BINARY |1 | |Enabling camera DHCP. If the value is “true” (0x01), the value of these fields should be ignored: “Camera IP”, “Subnet Mask”, “Default Gateway”

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A2(162)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code

###3.3 User Verification
**[Request]**  

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A3(163)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A3(163)|Camera MAC address|Camera IP address|        |0x0001|0x0004
**User_Privilege**|

Ret code: 0->OK, else Error code

**User_Privilege:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description|Default value
------------------------|----------|-------------------|------------|-----------|-------------
Privilege               |BF_BINARY |4|**1:** (Admin); **2:** (User)|User‟s privilege|2

###3.4 Change Administrator’s ID and Password
**[Request]**  

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A4(164)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0100 (256)
**Authentication**|**Change_ID**|

**Change_ID:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description
------------------------|----------|-------------------|------------|-----------
Encrypted ID            |BF_TEXT   |64|Null-terminated string|With Bas64 encoding
Encrypted Password      |BF_TEXT   |64|Null-terminated string|With Bas64 encoding

**Note:** Some camera model may not support changing administrator‟s identification

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A4(164)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code

###3.5 Query Supported Optional Functions
**[Request]**  

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A5(165)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A5(165)|Camera MAC address|Camera IP address|        |0x0001|Maximum length:0x00F0(240)
**List of supported optional functions**|

Ret code: 0->OK, else Error code

**List of supported optional functions:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description|Default value
------------------------|----------|-------------------|------------|-----------|-------------
OP Code1                |BF_BINARY |2|                 |            |           |
OP Code2                |BF_BINARY |2|                 |            |           |
...                     |
EOL                     |BF_BINARY |2|                 |0           |End of list|0

**Note:** The OP code of “basic functions”(i.e. 0x00A1-0x00A5) should not be listed here

###3.6 Get Network Advanced Information
**[Request]**  

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A6(166)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A6(166)|Camera MAC address|Camera IP address|        |0x0001|0x020D (525)
**Advance_Network**|

Ret code: 0->OK, else Error code

**Advance_Network:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description|Default value
------------------------|----------|-------------------|------------|-----------|-------------
Reserved                |N/A       |1                  |            |Reserved field|
PPPoE User‟s ID         |BF_TEXT|64|Null-terminated string of ASCII character|The ID for using with PPPoE service (in plain-text).Maximum length of character is 63.|
PPPoE User‟s Password   |BF_TEXT|64|Null-terminated string of ASCII character|The ID for using with PPPoE service (in plain-text).Maximum length of character is 63.|
Advanced Network Settings|BF_BINARY|1|**Bit00:** UPnP Setting (0- Turn off; 1- Turn on); **Bit01:** DDNS Setting (0- Turn off; 1- Turn on); **Bit02:** PPPoE Setting (0- Turn off; 1- Turn on)|Advanced network settings. These flags indicate the current settings of advanced network related services|0
Operation Status         |BF_BINARY|1|**Bit00:** UPnP Status (0- OFF; 1- ON); **Bit01:** DDNS Status (0- OFF; 1- ON); **Bit02:** PPPoE Status (0- OFF; 1- ON)|The current operation status of advanced network related services|0
Current DDNS Provider Index|BF_BINARY|1|**0 – 0xFE:** index of item in DDNS provider list; **0xFF:** means the default status, no any DDNS provider being chosen|The index of DDNS service in “DDNS Providers List”|0xFF
DDNS User‟s ID|BF_TEXT|64|Null-terminated string of ASCII character|The ID for using with DDNS service (in plain-text). Maximum length of character is 63.|
DDNS User‟s Password|BF_TEXT|64|Null-terminated string of ASCII character|The password for using with DDNS service (in plain-text). Maximum length of character is 63.|
DDNS Server|BF_TEXT|64|Null-terminated string of ASCII character|The domain name of DDNS server. Maximum length of character is 63.|
Length of DDNS Providers List|BF_BINARY|1| |the length of the next list, max length is 200|0
DDNS Providers List|BF_TEXT|Max 200|Null-terminated string of ASCII character|The List of DDNS Provider (separated by ;)|

* - The default value for these fields depends on product specification.

###3.7 Set Network Advanced Settings
**[Request]**  

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A7(167)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0144 (324)
**Authentication**|**Set_Advance_Network**

**Set_Advance_Network:** with the following data structure

Field name              |Field type|Field length (Byte)|Valid values|Description
------------------------|----------|-------------------|------------|-----------
PPPoE User‟s Authentication Update|N/A|1|**0:** Do not change PPPoE user‟s id and password; **1:** Commit new PPPoE user‟s id and password|This flag is indicated of whether the value in field “PPPoE” User‟s ID” and “PPPoE User‟s Password” is need to commit to camera.
PPPoE User‟s ID|BF_TEXT|64|Null-terminated string of ASCII character|The ID for using with PPPoE service (in plain-text).Maximum length of character is 63.
PPPoE User‟s Password   |BF_TEXT|64|Null-terminated string of ASCII character|The ID for using with PPPoE service (in plain-text).Maximum length of character is 63.
Advanced Network Settings|BF_BINARY|1|**Bit00:** UPnP Setting (0- Turn off; 1- Turn on); **Bit01:** DDNS Setting (0- Turn off; 1- Turn on); **Bit02:** PPPoE Setting (0- Turn off; 1- Turn on)|Advanced network settings. These flags indicate the current settings of advanced network related services
Advanced Network Settings Mask|BF_BINARY|1|**Bit00:** UPnP Mask (0- OFF; 1- ON); **Bit01:** DDNS Mask (0- OFF; 1- ON); **Bit02:** PPPoE Mask (0- OFF; 1- ON)|The bit mask of settings of advanced network related services. If the mask bit is OFF, the value of related item in “Advanced Network Settings” would be ignored by camera.
Set DDNS Provider Index|BF_BINARY|1|**0 – 0xFE:** index of item in DDNS provider list; **0xFF:** Do not change current DDNS provider related settings|The index of DDNS service in “DDNS Providers List”. The “DDNS Providers List” is listed in **“Get Network Advanced Settings”** reply packet. Note: if the value is 0xFF, the field “DDNS User‟s ID” and field “DDNS User‟s Password” should be ignored by camera.
DDNS User‟s ID|BF_TEXT|64|Null-terminated string of ASCII character|The ID for using with DDNS service (in plain-text). Maximum length of character is 63.
DDNS User‟s Password|BF_TEXT|64|Null-terminated string of ASCII character|The password for using with DDNS service (in plain-text). Maximum length of character is 63.
DDNS Server|BF_TEXT|64|Null-terminated string of ASCII character|The domain name of DDNS server. Maximum length of character is 63.

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Ret Code|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A7(167)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code

###3.8 Get Wireless Information

**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A8(168)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A8(168)|Camera MAC address|Camera IP address|        |0x0001|0x00FC (252)
**Get_Wireless**|

Ret code: 0->OK, else Error code

**Get_Wireless:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description|Default value
----------------|----------|-------------------|------------|-----------|-------------
Enable Wireless |BF_BINARY |1 |**0:** Disabled; **1:** Enabled|Wireless function status|0
Wireless Channel|BF_BINARY |1 |**0:** Auto, **otherwise** the number of channel|Current channel of wireless being set.|0
SSID            |BF_TEXT   |36|Null-terminated string|The SSID of wireless Note: The actual length limit for SSID is 32
Current Settings|BF_BINARY |4 |**Bit00~03:** Wireless Mode (0-Infrastructure; 1-Ad-hoc); **Bit04~07:** Encryption (0-None; 1-WEP; 2-TKIP; 3-AES; 4-TKIP&AES); **Bit08~11:** Authentication (0-Open; 1-Shared; 2-Open and Shared; 3-WPA-PSK; 4-WPA2; 5-WPA/WPA2); **Bit12~15:** WEP Key Length (0-64bits; 1-128bits); **Bit16~19:** WEP Key Format (0-ASCII; 1-Hex); **Bit20~23:** WEP Default Key (0-WEP Key1; 1-WEP Key2; 2-WEP Key3; 3-WEP Key4); **Bit24~27:** TX Rate (0-Auto; 1-1M; 2-2M; 3-5.5M; 4-11M; 5-6M; 6-9M; 7-12M; 8-18M; 9-24M; 10-36M; 11-48M; 12-54M)|The current settings of wireless.Bit00 means the least significant bit of the value. Note: the possible value of each filed depends on the fields in **“Supported value for wireless settings”** below|0
WEP Key1        |BF_TEXT   |32|Null-terminated string|The Key1 of WEP Note: The actual length limit for WEP key is 26
WEP Key2        |BF_TEXT   |32|Null-terminated string|The Key2 of WEP Note: The actual length limit for WEP key is 26
WEP Key3        |BF_TEXT   |32|Null-terminated string|The Key3 of WEP Note: The actual length limit for WEP key is 26
WEP Key4        |BF_TEXT   |32|Null-terminated string|The Key4 of WEP Note: The actual length limit for WEP key is 26
WPA Key         |BF_TEXT   |68|Null-terminated string|The Key of WPA Note: The actual length limit for WPA key is 64
Supported value for wireless settings:|
Channel Range   |BF_BINARY |4 |**Bit00-** Channel 1; **Bit01-** Channel 2; **Bit02-** Channel 3; **...**|Bitmask of supported channels. The least significant bit is channel 1, and the next bit is channel 2, vice versa. The value of this field depends on the region on which the products are sold.
Wireless Mode   |BF_BINARY |1 |**Bit00-** Infrastructure; **Bit01-** Ad-hoc; **Bit02-**; **Bit03-**; **Bit04-**; **Bit05-**; **Bit06-**; **Bit07-**|
Encryption      |BF_BINARY |1 |**Bit00-** None; **Bit01-** WEP; **Bit02-** TKIP; **Bit03-** AES; **Bit04-** TKIP&AES|
Authentication  |BF_BINARY |1 |**Bit00-** Open; **Bit01-** Shared; **Bit02-** Open&Shared; **Bit03-** WPA-PSK; **Bit04-** WPA2; **Bit05-** WPA//WPA2|
WEP Key Length  |BF_BINARY |1 |**Bit00-** 64bits; **Bit01-** 128bits; **Bit02-** 256bit; **Bit03-**; **Bit04-**; **Bit05-**; **Bit06-**; **Bit07-**|
WEP Key Format  |BF_BINARY |1 |**Bit00-** ASCII; **Bit01-** Hex; **Bit02-**; **Bit03-**; **Bit04-**; **Bit05-**; **Bit06-**; **Bit07-**|
WEP Default Key |BF_BINARY |1 |**Bit00-** WEP Key1; **Bit01-** WEP Key2; **Bit02-** WEP Key3; **Bit03-** WEP Key4; **Bit04-**; **Bit05-**; **Bit06-**; **Bit07-**|
TX Rate         |BF_BINARY |4 |**Bit00-** Auto; **Bit01-** 1M; **Bit02-** 2M; **Bit03-** 5.5M; **Bit04-** 11M; **Bit05-** 6M; **Bit06-** 9M; **Bit07-** 12M; **Bit08-** 18M; **Bit09-** 24M; **Bit10-** 36M; **Bit11-** 48M; **Bit12-** 54M; **Bit13-Bits31** (to be defined)|

* - The default value for these fields depends on product specification.

###3.9 Set Wireless Settings
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00A9(169)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x016E (366)
**Authentication**|**Set_Wireless**|

**Set_Wireless:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
Enable Wireless |BF_BINARY |1 |**0:** Disabled; **1:** Enabled|Wireless function status
Wireless Channel|BF_BINARY |1 |**0:** Auto, **otherwise** the number of channel|The channel of wireless. Note: only supported channels can be set.
SSID            |BF_TEXT   |36|Null-terminated string|The SSID of wireless Note: The actual length limit for SSID is 32
Wireless Settings|BF_BINARY |4 |**Bit00~03:** Wireless Mode (0-Infrastructure; 1-Ad-hoc); **Bit04~07:** Encryption (0-None; 1-WEP; 2-TKIP; 3-AES; 4-TKIP&AES); **Bit08~11:** Authentication (0-Open; 1-Shared; 2-Open and Shared; 3-WPA-PSK; 4-WPA2; 5-WPA/WPA2); **Bit12~15:** WEP Key Length (0-64bits; 1-128bits); **Bit16~19:** WEP Key Format (0-ASCII; 1-Hex); **Bit20~23:** WEP Default Key (0-WEP Key1; 1-WEP Key2; 2-WEP Key3; 3-WEP Key4); **Bit24~27:** TX Rate (0-Auto; 1-1M; 2-2M; 3-5.5M; 4-11M; 5-6M; 6-9M; 7-12M; 8-18M; 9-24M; 10-36M; 11-48M; 12-54M)|The value of wireless settings. Note: Please refer to Get Wireless Settings function for the valid value of each field.
WEP Key1        |BF_TEXT   |32|Null-terminated string|The Key1 of WEP Note: The actual length limit for WEP key is 26
WEP Key2        |BF_TEXT   |32|Null-terminated string|The Key2 of WEP Note: The actual length limit for WEP key is 26
WEP Key3        |BF_TEXT   |32|Null-terminated string|The Key3 of WEP Note: The actual length limit for WEP key is 26
WEP Key4        |BF_TEXT   |32|Null-terminated string|The Key4 of WEP Note: The actual length limit for WEP key is 26
WPA Key         |BF_TEXT   |68|Null-terminated string|The Key of WPA Note: The actual length limit for WPA key is 64

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00A9(169)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code

###3.10 Reset Camera
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00AA(170)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00AA(170)|Camera MAC address|Camera IP address|        |0x0001|0x0010 (16)
**Execution_Status**|

Ret code: 0->OK, else Error code

###3.11 Reset Camera to Factory Settings
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00AB(171)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00AB(171)|Camera MAC address|Camera IP address|        |0x0001|0x0010 (16)
**Execution_Status**|

Ret code: 0->OK, else Error code

###3.12 Get System Date-time

**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00AC(172)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00AC(172)|Camera MAC address|Camera IP address|        |0x0001|0x0064(100)
**Get_System_Datetime**|

Ret code: 0->OK, else Error code  
**Get_System_Datetime:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description|Default value
----------------|----------|-------------------|------------|-----------|-------------
Date-time |BF_TEXT |16|Null-terminated string|Format: YYYYMMDDHHmmss
Time-zone |BF_BINARY|2| |**If** the value < 256 (Time-zone id format) (The low byte: time-zone id: please refer to Table 1; (The high byte: 0)) **Else** (hour differential with GMT format) (The low byte: 0;The high byte: the differential hour with GMT, for example: +1: 0x1; +2: 0x2; -1: 0xFF; -2: 0xFE;...)|0
Daylight Saving Time|BF_BINARY|1|**0:** Disabled; **1:** Enabled; **0xFF:** Not support|Indicate that the camera uses daylight saving time|0
NTP Enabled|BF_BINARY|1|**0:** Disabled; **1:** Enabled|Enabling NTP function|0
NTP Server|BF_TEXT|64|Null-terminated string|Domain name of NTP server
Reserved|BF_BINARY|16| |Reserve for future use

* - The default value for these fields depends on product specification.

###3.13 Set System Date-time
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00AD(173)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x00E4 (228)
**Authentication**|**Set_System_Datetime**

**Set_System_Datetime:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
Date-time |BF_TEXT |16|Null-terminated string|Default 00000000000000 not chang time; Format: YYYYMMDDHHmmss
Time-zone |BF_BINARY|2| |**If** the value < 256 (Time-zone id format) (The low byte: time-zone id: please refer to Table 1; (The high byte: 0)) **Else** (hour differential with GMT format) (The low byte: 0;The high byte: the differential hour with GMT, for example: +1: 0x1; +2: 0x2; -1: 0xFF; -2: 0xFE;...)
Daylight Saving Time|BF_BINARY|1|**0:** Disabled; **1:** Enabled; **0xFF:** Not support|Set the camera to use daylight saving time
NTP Enabled|BF_BINARY|1|**0:** Disabled; **1:** Enabled|Enabling NTP function
NTP Server|BF_TEXT|64|Null-terminated string|Domain name of NTP server
Reserved|BF_BINARY|16| |Reserve for future use

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00AD(173)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code  

###3.14 Get Wireless Site-survey Information

Get site-survey result from camera. Camera will response wireless station list to client Note: Some camera may ask client calling “Initiate Wireless Site-survey” function before this function being requested.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00AE(174)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00AE(174)|Camera MAC address|Camera IP address|        |0x0001|***
**Wireless_Station_List**

Ret code: 0->OK, else Error code  
**Wireless_Station_List:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description|Default value
----------------|----------|-------------------|------------|-----------|-------------
Site1 SSID|BF_TEXT|33|Null-terminated string|Maximum character length is 32
Site1 Signal Strength|BF_BINARY|1|0-100|Signal strength of site surveyed. The higher value mean stronger signal.
Site1 Wireless Settings|BF_BINARY|2|**Bit00~03:** Wireless Mode(0-Infrastructure; 1-Ad-hoc); **Bit04~07:** Encryption(0-None;1-WEP; 2-TKIP; 3-AES; 4-TKIP&AES; 15-Unsupported); **Bit08~11:** Authentication(0-Open; 1-Shared; 2-Open and Shared; 3-WPA-PSK;4-WPA2; 5-WPA/WPA2; 15-Unsupported); **Bit12~15:** Channel(0~15-Channel; 1~16)|Related wireless settings of Site1
Site2 SSID|BF_TEXT|33|Null-terminated string|Maximum character length is 32
Site2 Signal Strength|BF_BINARY|1|0-100|Signal strength of site surveyed. The higher value mean stronger signal.
Site2 Wireless Settings|BF_BINARY|2|**Bit00~03:** Connection (0-Infrastructure; 1-Ad-hoc); **Bit04~07:** Encryption (0-None; 1-WEP; 2-TKIP; 3-AES; 4-TKIP&AES; 15-Unsupported); **Bit08~11:** Authentication(0-Open; 1-Shared; 2-Open and Shared; 3-WPA-PSK; 4-WPA2; 5-WPA/WPA2; 15-Unsupported); **Bit12~15:** Channel(0~15-Channel; 1~16)|Related wireless settings of Site2
...| | | |(Maximum number of site per packet: 20 sites)|
Reserved|BF_BINARY|2| |Reserve for future use|0
CNT/EOL|BF_BINARY|2| |CNT: List is to be continued in next packet. EOL: End of list See *|CNT:0xFFFF; EOL:0x0000

* - Note: For example, if camera found 30 wireless sites, the following messages will be replied:  
Replay message header

Reply Message Header| |Last 4 bytes| |
--------------------|---------------------|------|------
Reply Message Header|\<first 20 sites list\>|0x0000|0xFFFF
Reply Message Header|\<last 10 sites list\> |0x0000|0x0000

###3.15 Get Simple Wireless Settings
This function is an easier version of getting wireless settings.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00AF(175)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00AF(175)|Camera MAC address|Camera IP address|        |0x0001|0x006C(108)
**Wireless_Simple_Setting**|

Ret code: 0->OK, else Error code  
**Wireless_Simple_Setting:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description|Default value
----------------|----------|-------------------|------------|-----------|-------------
Enable Wireless|BF_BINARY|1|**0:** Disabled; **1:** Enabled| |0
SSID|BF_TEXT|36|Null-terminated string|The SSID of wireless Note: The actual length limit for SSID is 32|
Wireless Mode|BF_BINARY|1|**0:** Infrastructure; **1:** Ad-hoc|
Wireless Channel|BF_BINARY|1|**0:** Auto, **otherwise** the number of channel.|Current channel of wireless being set.|0
Authentication|BF_BINARY|1|**0:** Open; **1:** Shared; **2:** Open & Shared; **3:** WPA-PSK; **4:** WPA2; **5:** WPA/WPA2|Authentication method|0
Encryption|BF_BINARY|1|**0:** None; **1:** WEP; **2:** TKIP; **3:** AES; **4:** TKIP&AES|Encryption method|0
Key|BF_TEXT|65|Null-terminated string|The general key. Maximum length of character is 64
Encryption capability supported by camera|BF_BINARY|1|**Bit00**-None; **Bit01**-WEP; **Bit02**-TKIP; **Bit03**-AES;**Bit04**-TKIP&AES|The possible options of encryption supported by camera. The field is the combination of the option bit mask. Each bit mask means whether the method can be applied by the camera
Authentication capability supported by camera|BF_BINARY|1|**Bit00**-Open; **Bit01**-Shared; **Bit02**-Open & Shared; **Bit03**-WPA-PSK; **Bit04**-WPA2; **Bit05**-WPA/WPA2|The possible options of authentication supported by camera. The field is the combination of the option bit mask. Each bit mask means whether the method can be applied by the camera.

* -	The default value for these fields depends on product specification.

###3.16 Set Simple Wireless Settings
This function is an easier version of setting wireless.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00B0(176)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x00EC(236)
**Authentication**|**Wireless_Simple_Setting**

**Wireless_Simple_Setting:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
Enable Wireless|BF_BINARY|1|**0:** disabled; **1:** enabled
SSID|BF_TEXT|36|Null-terminated string|The SSID of wireless Note: The actual length limit for SSID is 32
Wireless Mode|BF_BINARY|1|**0:** infrastructure; **1:** ad-hoc
Wireless Channel|BF_BINARY|1|**0:** Auto, **otherwise** the number of channel|Select channel of wireless
Authentication|BF_BINARY|1|**0:** Open; **1:** Shared; **2:** Open & Shared; **3:** WPA-PSK; **4:** WPA2; **5:** WPA/WPA2|Authentication method
Encryption|BF_BINARY|1|**0:** None; **1:** WEP; **2:** TKIP; **3:** AES; **4:** TKIP&AES|Encryption method
Key|BF_TEXT|67|Null-terminated string|The general key. Maximum length of character is 64

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00B0(176)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**

Ret code: 0->OK, else Error code

###3.17 Initiate Wireless Site-survey
This function is for camera to initiate wireless site survey procedure. The camera response the time should wait by client to get site-survey result afterward.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00B1(177)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00B1(177)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code  
Note: Some camera need a period of time for doing site-survey function. Client use this function to inform camera to initiate the site-survey procedure. While camera receiving this request, it will response **Execution_Status** immediately to client. Then client should refer to the field “Wait Timer” in **Execution_Status** and should wait at least enough time before calling “Get Wireless Site-survey Information” to get the result of site-survey.

###3.18 Commit Settings
Force camera commit the previous settings sent.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00C0(192)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00C0(192)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**|

Ret code: 0->OK, else Error code  
Note: Some camera will not apply the settings given by the client via LANDAP‟s command. It needs the client to send this command „commit‟ to force camera adopt the settings being sent. Once the client found that camera support this command, it should issue this command to camera after other settings command being sent.

###3.19 Start WPS procedure
Call this function to initiate camera‟s WPS procedure.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00C1(193)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x008C (140)
**Authentication**|**WPS_Initial**

**WPS_Initial:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
WPS mode|BF_BINARY|1|**1:** PIN mode; **2:** PBC mode|The mode of the WPS procedure being initiated. The value should not be 0
PIN Code|BF_TEXT|11|Null-terminated string. Max length of|PIN code from „00000000‟ ~ „99999999‟. The value is only valid in PIN mode. Note: The maximum length of PIN code is 8.

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00C1(193)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**

Ret code: 0->OK, else Error code

Note: If the procedure is being initiated successfully, camera should return a „WPS Handle‟ to client by attached in the field „Extension‟ of „Execution_Status‟. This WPS will be used in the following command “Polling WPS status”  
**Execution_Status:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
Error Setting Num|BF_BINARY|4
Operation Status|BF_BINARY|4
Wait Timer|BF_BINARY|
Extension|BF_BINARY|4| |Value of WPS handle. Command “Polling WPS status” will use this value to check the procedure status

###3.20 Polling WPS status
Poll the status of WPS procedure being executed.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00C2(194)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080(128)
**Authentication**|**WPS Handle**

**WPS_Handle:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
Handle|BF_BINARY|4| |This value is gotten from camera by command “Start WPS Procedure”. Please refer to 3.18.

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00C2(194)|Camera MAC address|Camera IP address|        |0x0001|0x0010(16)
**Execution_Status**

Ret code: 0->OK, else Error code

Note: The camera use Execution_Status to response the procedure. If the camera can‟t recognize the handle value in request packet, camera would not reply any response.  
**Execution_Status:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description
----------------|----------|-------------------|------------|-----------
Error Setting Num|BF_BINARY|4| |Indicate of the reason of failure of WPS procedure.
Operation Status|BF_BINARY|4|**0:** Done; **2:** Wait|**Done:** means WPS successfully done. **Wait:** means that client should keep waiting WPS procedure.
Wait Timer|BF_BINARY|4|0
Extension|BF_BINARY|4|0

###3.21 Get WPS PIN Code
Get a new WPS PIN code generated by camera.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00C3(195)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00C3(195)|Camera MAC address|Camera IP address|        |0x0001|0x0010 (16)
**WPS_PIN_Encryption**|

Ret code: 0->OK, else Error code  
**WPS_PIN_Encryption:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description|Default value
----------------|----------|-------------------|------------|-----------|-------------
PIN Code|BF_BINARY|12| |WPS PIN Code for correspondent wireless AP (Encrypted in base64*)
Reserved|BF_BINARY|4|0| |0

###3.22 Query Network Status
Query network status of specified camera.  
**[Request]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFDFD|      |0x00C9(201)|Camera MAC address|Camera IP address|0x7777  |0x0001|0x0080 (128)
**Authentication**|

**[Reply]**

ID    |Seq\# |OP Code    |MAC               |IP               |Req Mode|PVer  |Body Length
------|------|-----------|------------------|-----------------|--------|------|-----------
0xFEEE|      |0x00C9(201)|Camera MAC address|Camera IP address|        |0x0001|0x0014(20)
**Network_Status**|

Ret code: 0->OK, else Error code  
**Network_Status:** with the following data structure

Field name      |Field type|Field length (Byte)|Valid values|Description|Default value
----------------|----------|-------------------|------------|-----------|-------------
Eth0 IP State|BF_BINARY|4|**0:** DHCP Success(user set to use DHCP); **1:** DHCP failed(user set to use DHCP, but DHCP is failed, so still use fixed IP); **2:** Fixed IP|The camera‟s IP is DHCP IP or fixedIP
Eth0 IP|BF_BINARY|4| |The Eth0 IP of camera|0
PPPoE State|BF_BINARY|4|**0:** disabled; **1:** processing; **2:** success; **3:** failed|The value of camera‟s PPPoE state
PPPoE IP|BF_BINARY|4| |The PPPoE IP of camera|0
Error code|BF_BINARY|4|**0:** success; **1:** can't find modem; **2:** authentication failed; **3:** ISP response error|Error code(Only valid while "PPPoE State" is 3)|0