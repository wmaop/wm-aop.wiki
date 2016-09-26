## wm-aop
### 1.1.1 - 26/09/2016
* Updates for exception handling and sequential, multiple content when setting up a CannedResponse

### 1.1.0 - 03/07/2016
* Introduction of scope
* Update to RESTful services.  Note the change to _enabled_ which is now _state_

### 1.0.2 - 06/06/2016
* Rafactoring to align assertions with general interceptor handling
* Improved RESTful handling for defining aspect, etc

## wm-aop-util
### 1.1.0 - 03/07/2016
* Update of JEXL to 3.0

### 1.0.1 - 06/06/2016
* General refactoring

## wm-jbehave
### 1.1.1 - 26/09/2016
* Updates for exception handling to allow checking for exception message in the pipeline 
* Allowed fixed response mock to sequentially return multiple values

### 1.1.0 - 03/07/2016
* Update to support latest versions

### 1.0.1 - 06/06/2016
* General refactoring

## OrgWmAOP
### 1.1.0 - 03/07/2016
* Introduction of scope on most RESTful calls
* Update to definition of RESTful services.  Note the change to _enabled_ which is now _state_

### v1.0.4 - 06/06/2016
* Updated handling of RESTful interactions.
* General code refactoring

### v1.0.3
* Recompiled classes with JSE7 to ensure compatibility with wM 9.0-9.6

### v1.0.2
* Correct class name references
* Known issue: Classes internally compiled for Java 8 limiting use on wM <9.7.   Future releases with ensure Java 7 compliance for all wM 9.x releases

## OrgWmAOPSample
### 1.1.0 - 03/07/2016
* Improved SOAPui coverage and samples

### 1.0.0 - 06/06/2016
* Initial release of some simple samples
* SoapUI tests to exercise BDD scenarios and direct Mock interaction.
* Known Issue - Lacking JBehave samples however in the interim, extensive JBehave tests exist in OrgWmAOPTest

## OrgWmAOPTest
### 1.1.0 - 03/07/2016
* General updates for new functionality

### 1.0.0 - 06/06/2016
* Initial release of included JBehave test to extensively exercise wm-jbehave functionality