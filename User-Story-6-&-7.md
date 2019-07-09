## User Story

As a maintainer of the system,
So that I can control the distribution of bikes,
I'd like docking stations not to accept more bikes than their capacity.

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