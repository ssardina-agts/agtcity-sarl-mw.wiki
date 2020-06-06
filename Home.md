# Agents in City Middleware

## Overview

As per issue [#9](https://github.com/ssardina-agts/agtcity-sarl-mw/issues/9):

It might help to think about three layers of assistance the middleware could provide.

* **Layer #1**: Raw percept data, as given to us by [EIS](https://github.com/eishub/eis) every single step. If the server sent it as XML that step, we pass that on in basic `Percept` form

* **Layer #2**: Aggregated data, percept data processed into data structures, and updated with a new belief set every step, based on the percept data in Layer #1. I see this as being most descriptive of the aggregator

* **Layer #3**: Aggregated data sent as specific city scenario oriented events emitted for SARL agents to react to. I see this being most useful for dynamic data, like resource nodes, wells positions, opponent positions.
    * This last layer seems like a lot of work, and is one of the reasons why we chose to just do it all in Prolog for JAS, the middleware already dumped everything we needed straight into the kb, no need for all this extra sarl event handling infrastructure specific to the city scenario :) The only big venture into SARL events and communications was the contract system, where cooperation was required. Having events emitted for percepts received just didn't make any sense, it's already in the knowledge base.


## Connection Entities

From the client perspective, we have the following entities:

1) The actual **SARL agent**.
2) The **entity** connections, as listed in the registration configuration file. For example, "connectionA1" or "entityA1". Each entity connection has a username and password to register into game server. Each entity connection corresponds to a real entity in the game, like a truck or a drone.
3) The **EI agent**, which is a middle-man between the SARL agent and the game server. It provides a high-level perspective of the server. Each EI agent could be registered to manage (control and sense) many entities. However, we create 1 EI agent per connection entity, in a one-to-one relation. The EI agent is the one used to sense and control each entity. We named the EI agent the same as the entity that it manages.
4) Finally, each entity has a **username/agent name** in the server. This username or agent name is used to authenticate in the server. It is also the name received in each percept as agent name. For example, "agentA1".

The MW refers to each entity by its name, as listed in the registration file `eismassimconfig.json`. It is totally transparent for the SARL developer that we are actually using an intermediate EI agent that is linked to the real entity.

A SARL agent will have one instance of an EI, with several EI agents, each controlling an entity with its same name. That is, EI agent "connectionA1" controls entity  "connectionA1" which has username "agentA1"

## Components;

* `eishub` is an external dependency that provides the generic Percept type, no changes were made to it.


## Sensing capabilities 

* A percept intended for a particular entity being controlled (registered to the EI) contains much more than just it's position. It contains what items it has, the result of its last action, whether or not it is currently at a facility etc... 
* What an agent perceives about other agents (including those in its own team) is much less information, simply: `entity(name, team, lat, lon, role)`. Also that percept apperas only if the sening entity is close and in the vissibility area of the entity, so it won't appear in every cycle.
* Wells and resourceNodes are facilities that are perceived only when visible. Additionally wells, like entities can be moved, via construction, destruction and construction at other locations.
* Jobs also disappear once they have been completed or have expired (jobs have a step after which they expire).


## Active vs Passive sensing

There are two ways SARL agents/framework can be designed to sense the game server:

* **ACTIVE SENSING**: The sensing cycle is explicitly programmed in the SARL agent with an continous `on` behavior. The behavior senses and emits an event after every sensing that the agent can react to.

* **PASSIVE SENSING**: The sensing is performed by a specific **space** and corresponding events are emited in that space that the SARL agents have access to (are attached to).

The current MW implements **active sensing**.



**Note:** it would not be adequate to have the sensing cycle done at in the skill, as actions in the skills are meant to be atomic and "terminating". The caller to a skill action would block until the action is finished.


## Game State Tracking

The MW provides a light tracking of the current state of the simulation as it has been observed from the entities being controlled via their percepts.

To do so, the MW re-uses several classes in [massim.protocol.scenario.city.data.*](https://github.com/ssardina-agts/agtcity-server/tree/master/protocol/src/main/java/massim/protocol/scenario/city/data) that are used to support the communication protocol by the server and client. (We also considered re-using similar classes used for management of the game state in the `server` package [massim.scenario.city.data.*](https://github.com/ssardina-agts/agtcity-server/tree/master/server/src/main/java/massim/scenario/city/data), but the classes in the `protocol` module are much lighter than those on the `server` package, and the data represented in `protocol` is identical to that given to the agents as `Percepts`, without having server related methods, such as  `purchaseItem()` in shop.

On the game server side, these classes are all integrated into a 
[massim.protocol.scenario.city.percept.CityStepPercept](https://github.com/ssardina-agts/agtcity-server/blob/master/protocol/src/main/java/massim/protocol/scenario/city/percept/CityStepPercept.java) as a "snapshop" game `RequestAction` percept step to be transmitted to the client as an XML message. 

In turn, the client takes such XML message and reconstructs the `CityStepPercept` which is then further translated into a [`EIS.iilang.Percept`](https://github.com/eishub/eis/blob/master/eis/src/main/java/eis/iilang/Percept.java) by the [EISMASSim framework](https://github.com/ssardina-agts/agtcity-server/blob/master/eismassim/src/main/java/massim/eismassim/entities/CityEntity.java#L33), which provides a further abstraction of a "percept". So, summarizing:

* **Server:** `CityStepPercept` -> `XM`.
* **Client:** `XML` -> `CityStepPercept` -> `EIS.iilang.Percept`


The MW obtains receives sensing and sends actions via EISMASSim in the form of a `EIS.iilang.Percept`, but there is no tool to build back the corresponding  `CityStepPercept` instance.

Thus, the MW provides a lighter abstraction of `CityStepPercept` by just keeping track of facilities, jobs, and entities. To do it re-uses the following classes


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



Secondly, it is evident that there is some information in these entity classes for converting city data to and from XML for the purpose of transmission as XML (what `eismassim` does behind the scenes via [EISEntity run() method](https://github.com/ssardina-agts/agtcity-server/blob/feature/items-in-shops/eismassim/src/main/java/massim/eismassim/EISEntity.java#L208):

1. receives an XML percept document from the server;
2. produces the relevant entity data object (the object we are re-creating with the aggregator);
3. reduces the city entity object to a EIS IIL compliant 'Percept' object via `requestActionToIIL()`;
4. the city entity data object is then thrown away (??).
5. the middleware is provided with the simplified 'Percept' collection. no less, no more.


### Entities

Entities are sensed in two ways:

1) The entity that senses receives a full snapshop of itself via various different single percepts, like `load(..)`, `speed(..)`, etc..
2) Other entities, team and opponent, that are within the visibility are sensed via the single percept `entity(name, team, lat, lon, role)`. So only a few information are seen. Interestingly every entity receives such percept of itself too!


## Vision-based Information

Entity agents perceive some things around them _within a specified vision radius_. Vision is determined by an entity's role:

* Entities from the other team. (Entities from the same team are perceived regardless of vision)
* Wells. (Wells can be moved, via construction, destruction and construction at other locations).
* Resource nodes
* Jobs also disappear once they have been completed or have expired (jobs have a step after which they expire).

## Tips & Gotchas

### Access EISHUB source code

When developing MW and SARL controllers, it will be convenient to be able to navigate the source code of EISHUB. Download the [source JAR file](https://github.com/eishub/mvn-repo/blob/master/eishub/eis/0.6.0/eis-0.6.0-sources.jar) and attach it in the IDE.


