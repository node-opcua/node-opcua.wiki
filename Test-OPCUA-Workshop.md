


# supported 

|**▲ Supported Profiles** |         |
|----------------------|---------|
| Standard UA Server   |  ?  |
| Embedded UA Server   |  :ok: |
| Micro Embedded Device Server|    :ok: |
| Nano Embedded Device Server |    :ok: |
| **▲ Supported Facets** ||
|DataAccess               |       :ok: |
|Methods                  |:ok: |
|Node Management          | ?|
|Auditing                 | No|
|Standard DataChange      | |
|Subscription                |   :ok: |
|Standard Event Subscription  |  :ok: |
|Client Redundancy             |  No
|Complex Types                  | :ok: |
|Enhanced DataChange||
|Subscription         |           :ok: |
|Redundancy Transparent |         No|
|Redundancy Visible      |        No|
|Embedded DataChange||
|Subscription        |            :ok: |
| **▲ Supported Transports** | |
|UA TCP - UA Binary              |:ok: |
|SOAP-HTTP, WS-Security,UA-XML   |No|
|SOAP-HTTP, WS-Security,UA-Binary| No|
|SOAP-HTTP, UA-Security,UA-Binary |No|
|**▲ Supported SecurityPolicy** ||
|None                           | :ok: |
|Basic128Rsa15                  | :ok: |
|Basic256                       | :ok: |
|**▲ Supported A&C Facets**||
|A&C Simple                 |:ok:|
|Address Space Instances    |No|
|Enable / Disable           |No|
|Alarm Type support         |:ok:|
|Acknowledgement support    |:ok:|
|Exclusive Alarm Types      |:ok:|
|Non-Exclusive Alarm Types  |:ok:|
|Support of previous alarm  instances.     |No|
|Dialog Condition Types     |No|
|A&E Wrapper Facet          |No|
|Historical Read raw data   |:ok:|
|Enhanced Historical support (5 cont.points, serverTimestamp) |No|
|Read processed data (list supported aggregates)| N/A |


# unsupported

testcases that the product does not support.

 :white_circle: supported
 :no_entry:   not supported

| c | **▲ Unsupported Unified Architecture testcases**   |
|---|----------------------------------------------------|
|  | **▲ Session**                                      |
| :white_circle:  |CreateSession() over an insecure channel with UA TCP and SecurityPolicy =None|
| :white_circle:|CreateSession() over a secure channel with UA TCP and SecurityPolicy=Basic128Rsa15|
| :white_circle:|ActivateSession() with user identity = username/password|
| :white_circle:|ActivateSession() with user identity = anonymous|
| :white_circle:|ActivateSession - change user in an existing session.|
| :white_circle:|Use CloseSession() to end session. If possible, verify that the following service calls to the session are rejected.|
| :white_circle:|Create and use multiple sessions.|
| :white_circle:|CreateSession() with an application instance certificate|
| :no_entry: |CreateSession() over a secure channel with HTTPS and SecurityPolicy =None.|
|:no_entry: |ActivateSession() with user identity = X509 certificate|
||▲ View Services|
|:white_circle:|Call Browse() on a single node in the address space. Repeat with other nodes.|
|:white_circle:|Call Browse() by specifying more than one node in a single call. Walk through the address space.|
|:white_circle:|Call Browse() using various Reference filters; e.g. only hierarchical references.|
|:white_circle:|Call Browse() using various NodeClass filters (e.g. to return Variable nodes only).|
|:white_circle:|Call Browse() with a filter to reduce the result information (e.g. omit BrowseName and ReferenceType).|
|:no_entry:|[obsolete] BrowseNext (Continuation Point)|
|:white_circle:|TranslateBrowsePathToNodeId to determine the NodeID of components (e.g. properties)|
|:no_entry:|[obsolete] TranslateBrowsePathToNodeId for non-hierarchical References|
|:white_circle:||Register()/UnregisterNodes() for one or more standard UA-defined Nodes (e.g. "Server") in a single call.|
|:white_circle:|Register()/UnregisterNodes() for one or more vendor-defined Nodes in a single call.|
|:white_circle:|Browse with Views.|
||▲ Attribute Services|
|:white_circle:|Read() attributes - as supported by the Client - for a standard UA-defined node (e.g. "Server"). Repeat with other nodes.|
|:white_circle:|Read() all supported attributes for a given vendor node in a single call. Vary the vendor nodes.|
|:white_circle:|Read() all supported attributes on a given node while specifying a MaxAge value.|
|:white_circle:|Read() the value attribute while specifying an encoding (not "default"). Vary the encoding.|
|:white_circle:|Read() a value that is an array while varying the IndexRange to include specific indexes, the first X, the last X, the middle X. Vary the number of dimensions (e.g. "1:2,1:2" or "1:2,1:2,1:2" etc.) - if available. |
|:white_circle:|Write() one or more Value attributes (WriteAccess permitted) for one or more nodes in a single call. Vary nodes.|
|:white_circle:|Write() a value that is an array using the IndexRange to vary the number of elements, e.g. all, first X, last X, middle X. Repeat for multi-dimension arrays, if available.|
||▲ Method Services|
|:white_circle:|Call() a method defined by the vendor (not any of the OPC UA defined methods). Vary the methods to ensure different method signatures are covered, e.g. no parameters, in-parameters only, out-parameters only, in and out parameters etc.|
||▲ Information Model|
|:white_circle:|Browse() for standard folders: Objects, Types, ReferenceTypes, ObjectTypes, VariableTypes, DataTypes, and Views.|
|:white_circle:|Browse() the Types folder and verify standard types are exposed, e.g. BaseObjectType, FolderType, Reference Types, DataTypes (scalar types and standard structures).|
|:white_circle:|Browse() the Server Object for ServerCapabilities, ServerDiagnostics, ServerStatus, VendorServerInfo, and any other standardized components.|
|:white_circle:|Browse() the ServerDiagnostics.SessionDiagnosticsArray and verify the Client connection and its details can be read|
||▲ Subscription Services|
|:no_entry:|[obsolete] Create empty Subscription|
|:white_circle:|Modify an existing subscription by varying subscription properties (e.g. publishingInterval and keepAlive etc.) and verify subscription behavior.|
|:white_circle:| Delete an existing Subscription|
|:white_circle:|SetPublishingMode() to enable/disable publishing. Test with multiple subscriptions if available.|
|:no_entry:|[obsolete] Publish Service to request attribute value changes|
|:white_circle:|Publish() returns after keep-alive interval (no data-changes; hint: subscribe to static items).|
|:white_circle:|Issue multiple Publish() requests that are to be queued by the Server.|
|:white_circle:|[obsolete] Republish Service|
|:white_circle:|Create subscriptions with varying number of monitored items and different rate settings as supported by the client.| 
|:white_circle:|Verify that the server provides updates according to the specified publishing rate. Optionally use Write() service to trigger data changes.|
||▲ Redundancy|
|:no_entry:|TransferSubscription() to change ownership of a subscription to another Client.|
||▲ Eventing|
|:white_circle:|Subscribe to the Server Object's EventNotifier attribute. Specify some basic event fields in the select clause. Verify that events are notified.|
|:no_entry:|Subscribe with a filter for EventType, Priority etc. Verify that events match the filter criteria.|
|:no_entry:|[obsolete] Publish Service delivers event notifications matching the filter.|
|:white_circle:|Browse the address space for other nodes that support event subscriptions (other than the Server object). Subscribe to any of these.|
||▲ Data Change|
|:white_circle:|Add Monitored Items (value attribute of variables)|
|:white_circle:|Modify the state of One or more monitored items in a single SetMonitoringMode() call, e.g. disabled, reporting, or sampling.|
|:white_circle:|[obsolete] Enable / disable publishing|
|:no_entry:|Create a trigger (SetTriggering()) to configure linked items. Verify that linked items are reported when the triggering item changes.|
|:white_circle:|Absolute Deadband filter.|
|:no_entry:|Modify an existing trigger (SetTriggering()) by adding/removing items to/from the trigger. Verify behavior.|
||▲ Node Management|
|:no_entry:|Add one or more nodes in a single AddNodes() call. Verify address-space for changes.|
|:no_entry:|Delete one or more nodes in a single DeleteNodes() call. Verify address-space for changes.|
|:no_entry:|Add one or more references in a single AddReferences() call. Verify address-space for changes.|
|:no_entry:|Delete one or more references in a single DeleteReferences() call. Verify address-space for changes.|
||▲ Alarm and Condition|
|:white_circle:|Browse() the Types folder for supported Alarm types and Condition types.|
|:white_circle:|Call CreateMonitoredItems() for an Event Notifier. Specify event fields to be returned. Specify a simple filter (e.g. if (Severity > 400)). Vary the selection and the filter.|
|:no_entry:|[obsolete] Publish service delivers Alarm and Condition events|
|:no_entry:|Call ConditionRefresh for a subscription while at least one Condition is in an interesting state (e.g. an Alarm is active). Verify that this Condition state is reported.|
|:no_entry:|Modify the state of a Condition by calling the Enable/Disable methods. Verify the reporting behaviour.|
|:no_entry:|Call the Acknowledge Method for an Alarm that requires acknowledgement.|
|:no_entry:|Call the Confirm Method for an Alarm that requires confirmation.|
|:no_entry:|[obsolete] Dialog Condition including Respond Method|
||▲ Historical Access|
|:no_entry:|Historical Raw Data Facet -- basic historical access, ReadRaw. Where the time range is specified using a start time, stop time and number of values (a minimum of two of the three).|
|:no_entry:|Historical Raw Data Facet -- support minimum 2 continuation points|
|:no_entry:|HistoricalDataAtTime Server Facet -- Support reading historical data at a specified instance in time.|
|:no_entry:|HistoricalModifiedData Server Facet -- Supports maintaining old values for historical data that have been updated and the retrieval of these values.|
|:no_entry:|HistoricalAnnotation Server Facet -- Supports the entry and retrieval of annotations for historical data using the standard historical read raw functionality.|
|:no_entry:|HistoricalDataUpdate Server Facet -- Support Insert, Delete and Replace.|
|:no_entry:|HistoricalStructuredData Server Facet -- Support historical access for structured data. IF this is support structured data must be supported for all other historical conformance units (i.e. read raw, read at time etc).|
|:no_entry:|AggregateHistorical Server Facet -- Support historical read with aggregates|
|:no_entry:|EnhancedHistoricalData Server Facet -- Support at least 5 Continuation Points; support providing a ServerTimestamp in addition to the SourceTimestamp.|
|:no_entry:|BaseHistoricalEvent Server Facet -- Support retrieval of historical Events. This includes support for simple filtering of events.|
|:no_entry:|EnhancedHistoricalEvent Server Facet -- Support Insert, Replace, Update; support at least 5 continuation points.|
||▲ Discovery|
|:white_circle:|Call FindServers() on a remote LDS and specify a ServerURI to get a specific Server application.|
|:white_circle:|Call GetEndpoints() on the Server application that is the testee. Specify the desired transport profile in the request. 
|:white_circle:|Verify that only endpoints are returned that include this profile.|
|:white_circle:|Call FindServers() on a remote LDS to get the list of available Server applications. Verify that the Server application that is the testee is in this list.|
|:white_circle:|Call GetEndpoints() on the Server application that is the testee.|
||▲ Challenge|
|:no_entry:|Connect to multiple products in parallel, each with 10 or more items (more is better).|
|:no_entry:|Client and Servers recover from short network-interruption, i.e. 10-seconds. Session is not closed, Subscriptions continue to send notifications.|
|:no_entry:|Client and Servers recover from long network-interruption, i.e. 1-minute.|

Note: ▲ Challenge tests cases are supported 0.53
