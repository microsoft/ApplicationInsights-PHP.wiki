ApplicationInsights\Channel\Contracts\Message_Data
===============

Data contract class for type Message_Data.




* Class name: Message_Data
* Namespace: ApplicationInsights\Channel\Contracts
* This class implements: JsonSerializable




Properties
----------


### $_data

```
private mixed $_data
```

Data array that will store all the values.



* Visibility: **private**


### $_envelopeTypeName

```
private mixed $_envelopeTypeName
```

Needed to properly construct the JSON envelope.



* Visibility: **private**


### $_dataTypeName

```
private mixed $_dataTypeName
```

Needed to properly construct the JSON envelope.



* Visibility: **private**


Methods
-------


### \ApplicationInsights\Channel\Contracts\Message_Data::__construct()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::__construct()()
```

Creates a new MessageData.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::getEnvelopeTypeName()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::getEnvelopeTypeName()()
```

Gets the envelopeTypeName field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::getDataTypeName()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::getDataTypeName()()
```

Gets the dataTypeName field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::getVer()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::getVer()()
```

Gets the ver field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::setVer()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::setVer()($ver)
```

Sets the ver field.



* Visibility: **public**

#### Arguments

* $ver **mixed**



### \ApplicationInsights\Channel\Contracts\Message_Data::getMessage()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::getMessage()()
```

Gets the message field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::setMessage()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::setMessage()($message)
```

Sets the message field.



* Visibility: **public**

#### Arguments

* $message **mixed**



### \ApplicationInsights\Channel\Contracts\Message_Data::getSeverityLevel()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::getSeverityLevel()()
```

Gets the severityLevel field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::setSeverityLevel()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::setSeverityLevel()($severityLevel)
```

Sets the severityLevel field.



* Visibility: **public**

#### Arguments

* $severityLevel **mixed**



### \ApplicationInsights\Channel\Contracts\Message_Data::getProperties()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::getProperties()()
```

Gets the properties field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Message_Data::setProperties()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::setProperties()($properties)
```

Sets the properties field.



* Visibility: **public**

#### Arguments

* $properties **mixed**



### \ApplicationInsights\Channel\Contracts\Message_Data::jsonSerialize()

```
mixed ApplicationInsights\Channel\Contracts\Message_Data::\ApplicationInsights\Channel\Contracts\Message_Data::jsonSerialize()()
```

Overrides JSON serialization for this class.



* Visibility: **public**


