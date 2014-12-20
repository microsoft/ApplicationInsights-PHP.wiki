ApplicationInsights\Telemetry_Client
===============

Main object used for interacting with the Application Insights service.




* Class name: Telemetry_Client
* Namespace: ApplicationInsights





Properties
----------


### $_context

```
private \ApplicationInsights\ApplicationInsights\Channel\Telemetry_Context $_context
```

The telemetry context this client will use



* Visibility: **private**


### $_channel

```
private \ApplicationInsights\ApplicationInsights\Channel\Telemetry_Channel $_channel
```

The telemetry channel this client will use



* Visibility: **private**


Methods
-------


### \ApplicationInsights\Telemetry_Client::__construct()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::__construct()(\ApplicationInsights\ApplicationInsights\Telemetry_Context $context, \ApplicationInsights\ApplicationInsights\Channel\Telemetry_Channel $channel)
```

Initializes a new Telemetry_Client.



* Visibility: **public**

#### Arguments

* $context **ApplicationInsights\ApplicationInsights\Telemetry_Context**
* $channel **ApplicationInsights\ApplicationInsights\Channel\Telemetry_Channel**



### \ApplicationInsights\Telemetry_Client::getContext()

```
\ApplicationInsights\ApplicationInsights\Telemetry_Context ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::getContext()()
```

Returns the Telemetry_Context this Telemetry_Client is using.



* Visibility: **public**



### \ApplicationInsights\Telemetry_Client::getChannel()

```
\ApplicationInsights\ApplicationInsights\Channel\Telemetry_Channel ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::getChannel()()
```

Returns the Telemetry_Channel this Telemetry_Client is using.



* Visibility: **public**



### \ApplicationInsights\Telemetry_Client::trackPageView()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::trackPageView()(string $name, string $url, $duration, array $properties, array $measurements)
```

Sends an Page_View_Data to the Application Insights service.



* Visibility: **public**

#### Arguments

* $name **string** - &lt;p&gt;The friendly name of the page view.&lt;/p&gt;
* $url **string** - &lt;p&gt;The url of the page view.&lt;/p&gt;
* $duration **mixed**
* $properties **array** - &lt;p&gt;An array of name to value pairs. Use the name as the index and any string as the value.&lt;/p&gt;
* $measurements **array** - &lt;p&gt;An array of name to double pairs. Use the name as the index and any double as the value.&lt;/p&gt;



### \ApplicationInsights\Telemetry_Client::trackMetric()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::trackMetric()(string $name, double $value, \ApplicationInsights\Channel\Data_Point_Type::Value $type, integer $count, double $min, double $max, double $stdDev, array $properties)
```

Sends an Metric_Data to the Application Insights service.



* Visibility: **public**

#### Arguments

* $name **string** - &lt;p&gt;Name of the metric.&lt;/p&gt;
* $value **double** - &lt;p&gt;Value of the metric.&lt;/p&gt;
* $type **ApplicationInsights\Channel\Data_Point_Type::Value** - &lt;p&gt;The type of value being sent.&lt;/p&gt;
* $count **integer** - &lt;p&gt;The number of samples.&lt;/p&gt;
* $min **double** - &lt;p&gt;The minimum of the samples.&lt;/p&gt;
* $max **double** - &lt;p&gt;The maximum of the samples.&lt;/p&gt;
* $stdDev **double** - &lt;p&gt;The standard deviation of the samples.&lt;/p&gt;
* $properties **array** - &lt;p&gt;An array of name to value pairs. Use the name as the index and any string as the value.&lt;/p&gt;



### \ApplicationInsights\Telemetry_Client::trackEvent()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::trackEvent()(string $name, array $properties, array $measurements)
```

Sends an Event_Data to the Application Insights service.



* Visibility: **public**

#### Arguments

* $name **string**
* $properties **array** - &lt;p&gt;An array of name to value pairs. Use the name as the index and any string as the value.&lt;/p&gt;
* $measurements **array** - &lt;p&gt;An array of name to double pairs. Use the name as the index and any double as the value.&lt;/p&gt;



### \ApplicationInsights\Telemetry_Client::trackMessage()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::trackMessage()(string $message, array $properties)
```

Sends an Message_Data to the Application Insights service.



* Visibility: **public**

#### Arguments

* $message **string** - &lt;p&gt;The trace message.&lt;/p&gt;
* $properties **array** - &lt;p&gt;An array of name to value pairs. Use the name as the index and any string as the value.&lt;/p&gt;



### \ApplicationInsights\Telemetry_Client::trackRequest()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::trackRequest()(string $name, string $url, integer $startTime, integer $durationInMilliseconds, integer $httpResponseCode, boolean $isSuccessful, array $properties, array $measurements)
```

Sends an Message_Data to the Application Insights service.



* Visibility: **public**

#### Arguments

* $name **string** - &lt;p&gt;A friendly name of the request.&lt;/p&gt;
* $url **string** - &lt;p&gt;The url of the request.&lt;/p&gt;
* $startTime **integer** - &lt;p&gt;The timestamp at which the request started.&lt;/p&gt;
* $durationInMilliseconds **integer** - &lt;p&gt;The duration, in milliseconds, of the request.&lt;/p&gt;
* $httpResponseCode **integer** - &lt;p&gt;The response code of the request.&lt;/p&gt;
* $isSuccessful **boolean** - &lt;p&gt;Whether or not the request was successful.&lt;/p&gt;
* $properties **array** - &lt;p&gt;An array of name to value pairs. Use the name as the index and any string as the value.&lt;/p&gt;
* $measurements **array** - &lt;p&gt;An array of name to double pairs. Use the name as the index and any double as the value.&lt;/p&gt;



### \ApplicationInsights\Telemetry_Client::flush()

```
mixed ApplicationInsights\Telemetry_Client::\ApplicationInsights\Telemetry_Client::flush()()
```

Flushes the underlying Telemetry_Channel queue.



* Visibility: **public**


