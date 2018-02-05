## Objective:
This library was made for send data without a form in HTML, mainly using POST method. 

## History:
I need to send some data to another page, however the data was not in a form, but in a Javascript Array previously loaded. I could easily pass throught a simple GET method url, but as the project was getting bigger, the data volume has made the GET method impossible.

## How to Use:
Import the file "EasySendData.js" with a "<script>" tag to create an "_EasySendData" object. Use the create method to create a sender object.

## Methods:
### _EasySendData methods
* create()
  * **Description**: create and returns a Sender Object. Use this object to use the following operations:

### Sender Object
* setMethod(_method)
  * **Description**: set the send method. 
  * **Parameter**: a string with values "GET" (_EasySendData.METHOD_GET) or "POST" (_EasySendData.METHOD_POST).
* getMethod()
  * **Description**: returns the current method setted;
* setAction(_action)
  * **Description**: set the page or script that will process the data;
  * **Parameter**: a URL to the page or script;
* getAction()
  * **Description**: returns the current action attribute value;
* setTarget(_target)
  * **Description**: set the target frame where the action page will open.
  * **Parameter**: a string with the frame name or the HTML key values for the target attribute, like "_blank" (_EasySendData.TARGET_BLANK), "_self" (_EasySendData.TARGET_SELF), "_parent" (_EasySendData.TARGET_PARENT) or "_top" (_EasySendData.TARGET_TOP);
* getTarget()
  * **Description**: get the current target attribute value;
* addValue(_name, _value)
  * **Description**: add a new data value to be send. 
  * **Parameter**:
    * **_name**: a string with the value name;
    * **_value**: the value to be send;
* removeValue(_name)
  * **Description**: remove a value;
  * **Parameter**: a string with the value name to be removed.
* send()
  * **Description**: send the data to the action page