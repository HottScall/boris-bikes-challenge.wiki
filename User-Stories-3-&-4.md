# User Stories

_As a member of the public_
_So I can return bikes I've hired_
_I want to dock my bike at the docking station_

_As a member of the public_
_So I can decide whether to use the docking station_
_I want to see a bike that has been docked_

## Objects & Messages 

**Objects**

member_of_public (Customer)
DockingStation


**Messages**

dock_bike
bike_docked?

## Object & Message Communication

Customer <---- dock_bike ----> DockingStation 


Customer <---- bike_docked? ----> DockingStation
  



