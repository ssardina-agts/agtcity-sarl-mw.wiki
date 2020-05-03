# Agents in City Middleware

## Classes provided by server

The game server provides several classes that are used to represent percept information and support the communication protocol. These classes can be seen [here](https://github.com/ssardina-agts/agtcity-server/tree/master/protocol/src/main/java/massim/protocol/scenario/city/data)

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
