## User Story

_As a maintainer of the system,_
_So that I can control the distribution of bikes,_
_I'd like docking stations not to accept more bikes than their capacity._

_As a system maintainer,_
_So that I can plan the distribution of bikes,_
_I want a docking station to have a default capacity of 20 bikes._

## Objects & Messages


**Objects**

maintainer

docking_station 

customer 

bike 

**Messages **

docking_station_full


## Object & Messages Communication

bike <---- docking_station_full ----> docking_station 