Enclosed will be the Boris Bikes User Stories as defined in the challenge (see README.md for more details), the objects and methods within those stories and the basic communication between those Objects and Messages;

**User Stories **

_As a person,_
_So that I can use a bike,_
_I'd like a docking station to release a bike._

_As a person,_
_So that I can use a good bike,_
_I'd like to see if a bike is working_

**Objects & Messages **

Objects				Messages 

Person 								
DockingStation 			release_bike
Bike				working_bike?


**Object & Message Communication **

Bike    <—— working?  ——> true/false
DockingStation <—— release_bike ——> a Bike