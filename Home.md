Welcome to the com.castsoftware.labs.gosu wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **gosu** .gs file.
It manages the following aspects:
* Create objects and links for the following 
* Parse ***.gs**  file
  - generates Package,  uses,  class, interface, method, function ,  property and variable 


# In what situation should you install this extension?
When your  application uses **gosu**, especially  and you want to compute transactions.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists


# gosu  versions compatibility

This extension is compatible with following versions of gosu :

| gosu version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
 1.7 +

# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.7, 8.3.0 and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension is integrated to the normal process of a gosu analysis.

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
none.       
the extension will work both at analysis level (during UA analysis) as well as at application level (after all analyzers)


## Analysis processing
gosu
Analysis will be conducted as follow:       
* The UA analyzer will run on the selected source code, and gosu extension will be called to process the basic gosu language types.
  * 
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	<a message ...>         

* Check Analysis Unit content
  * Objects created will be reported in the log. The AU content will also reflect this.
    
Sample AU content:

<insert screen-shot of CMS AU content with specific object types created>


# What results can you expect?

Custom objects will be created in Analysis Service as follow:



## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | <aType>         |  <aType>        |  <explain the criteria for link creation >                      |

## Sample graphical view in Enlighten

<Insert here a representative GV depicting the custom objects created and their links with Java methods>


## List of quality rules 

none


# Known issues

- none reported


# Limitations and potential enhancements

- add any if known enhancement


# Versions

## Version 1.0.0 Release Notes
*  First public version

