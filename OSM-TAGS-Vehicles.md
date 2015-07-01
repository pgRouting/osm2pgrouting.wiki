# OSM tags

## Vehicles
Can be seen in more detail here:
http://wiki.openstreetmap.org/wiki/Map_Features#

Possible values: (all in lower case)
###Barrier whitelist

* [cattle_grid](http://wiki.openstreetmap.org/wiki/Tag:barrier%3Dcattle_grid) Bars in the road surface that allow wheeled vehicles but not animals to cross. 
Sometimes known as a Texas Gate, even outside of Texas
* [border_control](http://wiki.openstreetmap.org/wiki/Tag:barrier%3Dborder_control) This is a control point at an international border between two countries. Passports or other forms of ID will be checked.
* [checkpoint](http://wiki.openstreetmap.org/wiki/Tag:military%3Dcheckpoint) Place of a possible access to a restricted or secured area, where civilian visitors and vehicles will be controled by a military authority.
* [toll_booth](http://wiki.openstreetmap.org/wiki/Tag:barrier%3Dtoll_booth) A road usage toll or fee is collected here.
* [lift_gate](http://wiki.openstreetmap.org/wiki/Tag:highway%3Dtrunk) A lift gate (boom barrier) is a bar, or pole pivoted in such a way as to allow the boom to block vehicular access through a controlled point. 


***
	
### access tag whitelist
* [access](http://wiki.openstreetmap.org/wiki/Key:access) yes – The public has an official, legal right of access, i.e. it's a right of way (default value)
* [motorcar](http://wiki.openstreetmap.org/wiki/Key:motorcar) Access permission for (motor) cars
* [motor_vehicle](http://wiki.openstreetmap.org/wiki/Key:motor_vehicle)
* [vehicle](http://wiki.openstreetmap.org/wiki/Key:vehicle)
* [designated](http://wiki.openstreetmap.org/wiki/Tag:access%3Ddesignated)

***
	
### access tag blacklist
* [access : no](http://wiki.openstreetmap.org/wiki/Tag:access%3Dno) yno – No access for the general public. Consider using another tag indicating who can use the element
* [private](http://wiki.openstreetmap.org/wiki/Tag:access%3Dprivate) private – Only with permission of the owner on an individual basis
* [agricultural](http://wiki.openstreetmap.org/wiki/Key:agricultural)
* [forestry](http://wiki.openstreetmap.org/wiki/Key:forestry)
* [psv](http://wiki.openstreetmap.org/wiki/Key:psv)Access permission for Public Service Vehicles (UK), e.g. buses and coaches
* [emergency](http://wiki.openstreetmap.org/wiki/Key:access)

***	

### access tag restricted
* destination destination – Used for ways in designated local traffic areas, where traffic should only enter if its destination is within the area
* delivery - Only when delivering to the element.

***
	
### access tag 
* motorcar
* motor vehicle
* vehicle

***
	
### access tag hierarchy
* motorcar
* motor_vehicle
* vehicle
* access

***
	
### service tag restricted

* [parking_aisle](http://wiki.openstreetmap.org/wiki/Key:service)

***	
	
### ignored in grid
* ferry

***
	
### restriction_exception_tags
* motorcar
* motor_vehicle
* vehicle
