ApplicationInsights\Channel\Contracts\Event_Data
===============

Data contract class for type Event_Data.




* Class name: Event_Data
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


### \ApplicationInsights\Channel\Contracts\Event_Data::__construct()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::__construct()()
```

Creates a new EventData.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::getEnvelopeTypeName()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::getEnvelopeTypeName()()
```

Gets the envelopeTypeName field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::getDataTypeName()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::getDataTypeName()()
```

Gets the dataTypeName field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::getVer()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::getVer()()
```

Gets the ver field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::setVer()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::setVer()($ver)
```

Sets the ver field.



* Visibility: **public**

#### Arguments

* $ver **mixed**



### \ApplicationInsights\Channel\Contracts\Event_Data::getName()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::getName()()
```

Gets the name field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::setName()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::setName()($name)
```

Sets the name field.



* Visibility: **public**

#### Arguments

* $name **mixed**



### \ApplicationInsights\Channel\Contracts\Event_Data::getProperties()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::getProperties()()
```

Gets the properties field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::setProperties()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::setProperties()($properties)
```

Sets the properties field.



* Visibility: **public**

#### Arguments

* $properties **mixed**



### \ApplicationInsights\Channel\Contracts\Event_Data::getMeasurements()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::getMeasurements()()
```

Gets the measurements field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Event_Data::setMeasurements()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::setMeasurements()($measurements)
```

Sets the measurements field.



* Visibility: **public**

#### Arguments

* $measurements **mixed**



### \ApplicationInsights\Channel\Contracts\Event_Data::jsonSerialize()

```
mixed ApplicationInsights\Channel\Contracts\Event_Data::\ApplicationInsights\Channel\Contracts\Event_Data::jsonSerialize()()
```

Overrides JSON serialization for this class.



* Visibility: **public**


