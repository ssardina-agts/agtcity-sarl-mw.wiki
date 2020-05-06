# Agents in City Middleware

## Components;

* `eishub` is an external dependency that provides the generic Percept type, no changes were made to it.




## Classes provided by server

The game server provides several "data" classes that are used to support the communication protocol. These classes are in [massim.protocol.scenario.city.data.*](https://github.com/ssardina-agts/agtcity-server/tree/master/protocol/src/main/java/massim/protocol/scenario/city/data). The following is taken from [this discussion](https://github.com/ssardina-agts/agtcity-sarl-mw/issues/6#issuecomment-596394772):

This **'protocol' package** is much lighter than the 'server' package, and the data represented is identical to that given to the agents as **percepts** (no server related methods e.g. `purchaseItem()` in shop).

Secondly, it is evident that there is some information in these entity classes for converting city data to and from XML for the purpose of transmission as XML (what `eismassim` does behind the scenes via [EISEntity run() method](https://github.com/ssardina-agts/agtcity-server/blob/feature/items-in-shops/eismassim/src/main/java/massim/eismassim/EISEntity.java#L208):

1. receives an XML percept document from the server;
2. produces the relevant entity data object (the object we are re-creating with the aggregator);
3. reduces the city entity object to a EIS IIL compliant 'Percept' object via `requestActionToIIL()`;
4. the city entity data object is then thrown away (??).

- For representing facilities, the class `FacilityData`is provided with the following subclasses:
    - `ChargingStationData`
    - `DumpData`
    - `ShopData`
    - `StorageData`
    - `WorkshopData`
    - `ResourceNodeData`
    - `WellData`

- For representing jobs, the following classes are used:
    - `JobData`
    - `AuctionJobData`
    - `MissionData`


- Others:
    - StockData
