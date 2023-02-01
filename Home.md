Welcome to the com.castsoftware.uc.jms.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional `input methods` for JMS APIs, which is not covered by the standard configuration.  

<a name="situation"></a>
# In what situation should you install this extension?    
* The extension is applicable from AIP 8.3.25 (inception of QRs "through API requests") till 8.3.42 (the definitions are promoted in AIP 8.4.43).    
* When your JEE application uses JMS to acquire data (receive messages), and you want to enable User input check Data flow analyzer with accurate results regarding this input layer.    

How can one notice such a configuration is required ?     
* When the architecture review revealed that the application acquire data from an JMS queue or topic with JMS API, IBM MQ with JMS or Spring JMS.    
* When some System.Messaging methods are listed in the SecurityAnalyzer.log after the message :    
**`2019-06-12 23:05:34,945 INFO  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets Method without neither implementation nor definition:`**      
...    
[javax.jms-api-2.0.1]javax.jms.Message.getJMSTimestamp()    
[javax.jms-api-2.0.1]javax.jms.QueueBrowser.getEnumeration()     
[javax.jms-api-2.0.1]javax.jms.Connection.close()     
[javax.jms-api-2.0.1]javax.jms.Connection.createSession([rt.jar]boolean,[rt.jar]int)    
[javax.jms-api-2.0.1]javax.jms.Session.createQueue(ref [ee.minimum-1.2.1]java.lang.String)    
[javax.jms-api-2.0.1]javax.jms.Session.createBrowser(ref [javax.jms-api-2.0.1]javax.jms.Queue,ref [ee.minimum-1.2.1]java.lang.String)    
[javax.jms-api-2.0.1]javax.jms.ConnectionFactory.createConnection()    
**[javax.jms-api-2.0.1]javax.jms.BytesMessage.readUTF()**    
[javax.jms-api-2.0.1]javax.jms.MapMessage.getMapNames()    
**[javax.jms-api-2.0.1]javax.jms.MapMessage.getObject(ref [ee.minimum-1.2.1]java.lang.String)**    
**[javax.jms-api-2.0.1]javax.jms.ObjectMessage.getObject()**    
**[javax.jms-api-2.0.1]javax.jms.StreamMessage.readObject()**    
**[javax.jms-api-2.0.1]javax.jms.TextMessage.getText()**    
[javax.jms-api-2.0.1]javax.jms.JMSException.+ctor(ref [ee.minimum-1.2.1]java.lang.String)    
[javax.jms-api-2.0.1]javax.jms.JMSException.getLinkedException()    

**[spring-1.2.8]org.springframework.jms.core.JmsTemplate.receive()**
**[spring-1.2.8]org.springframework.jms.core.JmsTemplate.receiveAndConvert()**
**[spring-1.2.8]org.springframework.jms.core.JmsTemplate.receiveAndConvert(ref [rt-1.7.0_79]java.lang.String)**
**[spring-1.2.8]org.springframework.jms.core.JmsTemplate.receiveSelected(ref [rt-1.7.0_79]java.lang.String,ref [rt-1.7.0_79]java.lang.String)**
**[spring-1.2.8]org.springframework.jms.core.JmsTemplate.receiveSelected(ref [rt-1.7.0_79]java.lang.String)**

This means these methods are called but they are not defined.      

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:------------------------ |
| JMS                      | javax.jms.JMSConsumer                     | 8.3.43                  |
| JMS                      | javax.jms.BytesMessage                    | 8.3.43                  |
| JMS                      | javax.jms.MapMessage                      | 8.3.43                  |
| JMS                      | javax.jms.ObjectMessage                   | 8.3.43                  |
| JMS                      | javax.jms.StreamMessage                   | 8.3.43                  |
| JMS                      | javax.jms.TextMessage                     | 8.3.43                  |
| IBM WebSphere MQ classes for JMS| com.ibm.msg.client.jms.JmsMessageConsumer   | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.mq.jms.MQMessageConsumer            | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.mq.jms.MQQueueReceiver              | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.mq.jms.MQTopicSubscriber            | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.jms.BytesMessage                    | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.jms.MapMessage                      | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.jms.ObjectMessage                   | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.jms.StreamMessage                   | 8.3.43         |
| IBM WebSphere MQ classes for JMS| com.ibm.jms.JMSTextMessage                  | 8.3.43         |
| Spring JMS              | The 15 synchronous receive methods of JmsTemplate   | not yet (TBC)        |
| Spring JMS              | The 12 synchronous receive methods of JmsOperations   | not yet (TBC)      |
| Jakarta Messaging API  | jakarta.jms.JMSConsumer                     | not yet                  |
| Jakarta Messaging API  | jakarta.jms.BytesMessage                    | not yet                  |
| Jakarta Messaging API  | jakarta.jms.MapMessage                      | not yet                  |
| Jakarta Messaging API  | jakarta.jms.ObjectMessage                   | not yet                  |
| Jakarta Messaging API  | jakarta.jms.StreamMessage                   | not yet                  |
| Jakarta Messaging API  | jakarta.jms.TextMessage                     | not yet                  |

**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
| JMS                      | onMessage() (asynchronous receive)        | Defined by implicit Blackbox since AIP 8.3.40, thanks to AIPCORE-2114 | 
| Jakarta Messaging API    | onMessage() (asynchronous receive)        | To be defined by implicit Blackbox : Not yet  |    
| Spring JMS               | onMessage(M message, Session session) (asynchronous receive) | Defined by implicit Blackbox since AIP 8.3.42, thanks to AIPCORE-3752 |  
| Spring JMS               | Methods inherited from class org.springframework.jms.support.destination.JmsDestinationAccessor  receiveFromConsumer| not yet defined | 
 
and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.25** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that all the custom blackbox files, one is named **`JEE.JMS_2.1.0`** (version will vary) have been loaded correctly as follow:              

2019-06-13 00:44:13,500 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.jms.blackboxes\configuration\blackboxes\JEE.JMS.blackbox.xml     
2019-06-13 00:44:13,505 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating JEE.JMS_2.1.0**     
2019-06-13 00:44:13,674 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.read()     
[cast#lib]Network.read()     
[cast#lib]Network.read()     
[cast#lib]Network.read()     
...    


2) Check that the method `Receive()` is listed in the source methods     :    
2019-06-13 00:44:14,113 INFO  SecurityAnalyzer.TaintedInputAnalyzer .ctor Start search of flaw sources    
2019-06-13 00:44:14,113 INFO  SecurityAnalyzer.Utils FindInputs Start search of flaw sources    
2019-06-13 00:44:14,115 INFO  CastIL.EntryPointFinder FindInputs Starting search of inputs for [cast#lib]Network.read()    
2019-06-13 00:44:14,357 INFO  CastIL.EntryPointFinder FindInputs Inputs:     
 [cast#lib]Network.read() (373)    
... (approx. 350 predefined methods listed)    
 [System.Web]System.Web.UI.ITextControl.get_Text() (0)                    -- end of input predefined methods     

 **[JEE.JMS_2.2.0]com.ibm.mq.jms.MQMessageConsumer.receive() (1)**            -- custom definition for receive() is taken into account. The number (1) indicate the number of calls to this methods in application source code.    
...    

<a name="expect"></a>
# What results can you expect?

Dataflow analysis will be enabled correctly for JEE applications using JMS API client to read message synchronously from a queue.    
As a consequence, you may get flaws found in the log, and violations displayed in the Dashboard, as follow:     

TOBE :  add a screen-shot of Dashboard   


<a name="rules"></a>
## List of quality rules

none defined, but a set of 24 injection rules "through API requests" (as of AIP 8.3.41) will be further **enabled** thanks to this extension.   
In addition to REST Operations exposed by Spring MVC (extension >= 1.7.0), this extension defines data acquired from JMS queues and topics as tainted input.   


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- define more methods (if other data acquisition methods exist in the the JMS librarie(s))

<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
*  Define readUTF() as input method 
* It can be used in production, provided readUTF() is the method used to acquire data from JMS API.    


## Version 2.2.0 Release Notes
* Added classes from WebSphere MQ classes for JMS, found in App#6 of I...... (Spain) pilot      
* Tested for blackbox file loading only.    

## Version 2.3.1 Release Notes
* Added classe javax.jms.MessageConsumer, found in JAR [wlthint3client]   

## Version 2.4.0 Release Notes
* Added 15 methods for class JmsTemplate (Spring JMS)  

## Version 2.5.0 Release Notes 
* Moved all 51 definition from Network.read to Network.readAPI. This requires 8.3.25 as minimum (when Network.readAPI is defined).   
* Splitted the unique .blackbox file into 3 separate .blackbox files, to ease maintainance and better control promotion to AIP Core   
* Added 12 methods for interface JmsOperations (Spring JMS)
* Fix in 1 receiveSelected method of JmsTemplate (Spring JMS) 

## Version 2.5.1 Release Notes 
* Fix in .bak files (files removed), to avoid Warning during blackbox loading   

## Version 2.6.0 Release Notes
* Support of Jakarta Messaging API (Move for JEE 8.0 to Jakarta EE 9.0)

## Version 2.7.0 Release Notes
For future release, based on feedback


