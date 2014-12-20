ApplicationInsights\Channel\Contracts\Page_View_Data
===============

Data contract class for type Page_View_Data.




* Class name: Page_View_Data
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


### \ApplicationInsights\Channel\Contracts\Page_View_Data::__construct()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::__construct()()
```

Creates a new PageViewData.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getEnvelopeTypeName()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getEnvelopeTypeName()()
```

Gets the envelopeTypeName field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getDataTypeName()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getDataTypeName()()
```

Gets the dataTypeName field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getVer()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getVer()()
```

Gets the ver field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::setVer()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::setVer()($ver)
```

Sets the ver field.



* Visibility: **public**

#### Arguments

* $ver **mixed**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getUrl()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getUrl()()
```

Gets the url field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::setUrl()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::setUrl()($url)
```

Sets the url field.



* Visibility: **public**

#### Arguments

* $url **mixed**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getName()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getName()()
```

Gets the name field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::setName()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::setName()($name)
```

Sets the name field.



* Visibility: **public**

#### Arguments

* $name **mixed**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getDuration()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getDuration()()
```

Gets the duration field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::setDuration()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::setDuration()($duration)
```

Sets the duration field.



* Visibility: **public**

#### Arguments

* $duration **mixed**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getProperties()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getProperties()()
```

Gets the properties field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::setProperties()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::setProperties()($properties)
```

Sets the properties field.



* Visibility: **public**

#### Arguments

* $properties **mixed**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::getMeasurements()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::getMeasurements()()
```

Gets the measurements field.



* Visibility: **public**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::setMeasurements()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::setMeasurements()($measurements)
```

Sets the measurements field.



* Visibility: **public**

#### Arguments

* $measurements **mixed**



### \ApplicationInsights\Channel\Contracts\Page_View_Data::jsonSerialize()

```
mixed ApplicationInsights\Channel\Contracts\Page_View_Data::\ApplicationInsights\Channel\Contracts\Page_View_Data::jsonSerialize()()
```

Overrides JSON serialization for this class.



* Visibility: **public**


