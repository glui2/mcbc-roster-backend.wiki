# Attributes of Domain Objects
## Volunteer (aka User)
Attributes:
* First name
* Last name
* Email address
* Mobile number 
* Preferred roles
* Assigned Ministries
Permissions:
* Include non-availabilities
* View roster

## Team Leader (extends Volunteer)
Attributes:
* Ministry under care
Permissions:
* 

## Admin
Permissions:
* 

## Ministry
Attributes:
* Ministry Leader
* Ministry Name

## Roles
Attributes:
* Role name
* Ministry

## Unavailabilities
Attributes:
* Date
* Unavailable volunteers for the week

## Roster
Attributes:
* Roster date
* Rostered volunteers for the week


## Decision: PostgreSQL 
* Data is highly structured
* Free on Heroku for the first 10,000 rows
  * Risk: may exceed on the Unavailabilities tables, but can delete old rows if required since data durability is not as important