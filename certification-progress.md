|   	|   	| 
|---	|---	|
|**Address Space Model**   	|   |
| - Address Space Base   	| :white_check_mark:  |
| - Address Space WriteMask 	| :white_check_mark:  |
| - Address Space UserWriteMask 	|  :white_check_mark: skipped : 004 Err-002 Err-004 |
|**Attribute Service**   	|   	| 
| - Attribute Read| :white_check_mark:    	| 
| - Attribute Write Index| :white_check_mark:    	| 
| - Attribute Write StatusCode & TimeStamp |  :small_red_triangle:  	| 
| - Attribute Alternate Encoding |   	| 
| - Attribute Read Complex |   	| 
| - Attribute Write Values | :white_check_mark: ( skipped : 004)	| 
| - Attribute Write Complex|   	| 
|Auditing|   	| 
|Base Information | :white_check_mark:|
| **Data Access** | |
| - Data Access AnalogItemType  | :white_check_mark: :construction:  (:red_circle: 006,018,019,Err-002,Err-003)|
| - Data Access DataItem | :white_check_mark: |
| - Data Access MultiState | :construction:  |
| - Data Access PercentDeadBand | :construction:  |
| - Data Access Semantic Changes| :construction:  |
| - Data Access TwoState | :construction:  |
| - Data Access ArrayItemType| :baby_bottle:   |
| - Data Access ComplexNumber| :baby_bottle:   |
| - Data Access DoubleComplexNumber| :baby_bottle:   |
|**Monitoring Item Services** | :construction:  |
| - Monitor Basic          | :white_check_mark: |
| - Monitor Items 2        | :white_check_mark: |
| - Monitor Items 10       | :white_check_mark: |
| - Monitor Items 100       | :construction: (:red_circle: 002) |
| - Monitor Items 500       | :white_check_mark: |
| - Monitor Items 5000       | :white_check_mark: |
| - Monitor QueueSize_1    | :white_check_mark: |
| - Monitor QueueSize_02    | :white_check_mark: |
| - Monitor QueueSize_05    | :construction: (:red_circle: 006 007) |
| - Monitor QueueSize_10    |  :construction: (:red_circle: 004 005) |
| - Monitor QueueSize_ServerMax    |:baby_bottle: |
| - Monitor Value Change   | :construction: :red_circle: : (:red_circle: 014 015 033 034)  |
| - Monitor Complex Event Filter   |:baby_bottle: |
| - Monitor Item Deadband Filter   |:construction: (006 007) |
| - Monitor Triggering   |:construction:  |
| - Monitor Event |:construction:  |
| **Node Management Service** | not implemented |
| **Protocol and Enconding**  | |
| **Redundancy** | N/A |
| **Security** | |
|  - Security None  | |
|  - Security User Name Password  | |
|  - Security Use X509  | |
|  - Security Certificate Validation  | :construction:  :red_circle: 005, 009, 010, 033  |
|  - Security Certificate Administration  ||
|  - Security None CreateSession ActiveSession  ||
|  - Security Basic128Rsa15  | :white_check_mark: |
|  - Security Basic256  | :white_check_mark:  |
| - Protocol Configuration    | |
| - Protocol Soap Binary WS Security| N/A |
| - Protocol TCP Binary UA Security| :white_check_mark: |
| - Protocol Soap Xml WS Security| N/A |
| **Session Services**| |
| - Session General Service Behaviour |:white_check_mark: |
| - Session Base |:white_check_mark: :warning (:red_circle: 007 Err-003)|
|**Subscription Services**|  :construction:  	| 
| - Subscription Basic|   	:white_check_mark:| 
| - Subscription Minimum 1|  :white_check_mark: 	| 
| - Subscription Minimum 02|   	| 
| - Subscription Minimum 05|   	| 
| - Subscription Minimum 10|   	| 
| - Subscription Pub min 02| :white_check_mark:  	| 
| - Subscription Pub min 05|   	| 
| - Subscription Pub min 10|   	| 
| - Subscription Transfer | |
| **View Services**||
| - View Basic| :white_check_mark: :warning: (15,18,27)|
| - View Minimum Continuation points 01 | :white_check_mark: :warning: (12,15)|
| - View Minimum Continuation points 05 | :white_check_mark: |
| - View Minimum Continuation points 10 | :baby_bottle:  |
| - View Minimum Continuation points 50 | :baby_bottle: |
| - View RegisterNodes | :white_check_mark: |
| - View TranslateBrowsePath| :white_check_mark: :warning: (13)|



## Profiles

|||
|-----|-----|
| **Security Category** | |
|- Security Policy- None | :white_check_mark: |
|- Security Policy- Basic128Rsa15| :construction:   |
|- Security Policy- Basic256 | :construction: |
|**Server Category**||
|- Micro Embedded Device Server| :construction: |
|- Nano Embedded Device Server| :white_check_mark: |
|- Standard UA Server||
| **Transport Category** | N/A |
|- SOAP-HTTP WS-SC UA Binary|N/A |
|- SOAP-HTTP WS-SC UA XML| N/A |
|- SOAP-HTTP WS-SC UA XML UA Binary| N/A |
|- UA-TCP UA-SC Binary| :white_check_mark:|