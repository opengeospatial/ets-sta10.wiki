Things that need to be tested but are currently not.
* A.1 Sensing Core
  * Observations
    * validTime
    * phenomenonTime as a time interval
  * Datastreams
    * phenomenonTime auto generation and update
    * resultTime auto generation and update
    * observedArea auto generation and update
  * name entityProperty for Thing, Location, Sensor, Datastream and FeatureOfInterest
* A.2 Filtering Extension
  * All functions, both in $filter and $orderby
  * filtering by unitOfMeasurement/name (& symbol & definition)
  * Expand with sub-queries (like v1.0/Things?$select=@iot.id,description&$expand=Datastreams($select=@iot.id,description,unitOfMeasurement;$expand=ObservedProperty($select=name),Observations($select=@iot.id,phenomenonTime,result;$top=2;$orderby=phenomenonTime%20desc))