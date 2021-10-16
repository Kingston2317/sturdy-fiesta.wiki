# Functional Requirements
## User Management (Login / Signup):
* Types Of users:
    1. Customer
    2. Contractor
    3. Worker
    4. Admin
* Each type of user should have signup and login options except for admin

## Admin:
* Have control on each user
* Enter the details / update details of available lands / companies / material / transport and their prices

## Contractor:
* Labour contract vs full contract flexibility
* Different types of contractors(painting,plumbing,..)
* Give his quote per sq feet for both types of contracts based on construction quality needed (low / medium / high)
* Contractor availability
* Should be able to specify time taken for a construction
* He should be able to use the facility of Workers / Material provided here in this application.
* Should be able to get the details of customers and site.. For the ones he is working on.
* Should be able to see pending unassigned customer requests / requirements and give his quotes / accept / reject.. 
* If his quote is rejected he can able to give new quote.
* Should be able to manage multiple projects / customers in parallel
* Able to request the worker availability

## Customer:
* Can have multiple houses.
* House can be full contract,labour contract,self.
* House can be either half constructed or new one or maintenance.
* If he needs a contract should be able to give his requirements and request for a quote 
* Should be able to track the status of the request and accept or reject the quote given by the contractor
* Once a quote is accepted the request is closed.
* Labour availability for each type of work should be visible only for self.
* He can check for available shops for materials and their prices and also can order them.
* Able to request the worker availability


## Workers:
* Different types of workers(wood worker,painter,..)
* Give their expected wage per day.
* Give their availability.
* If a contractor/customer requests for the worker availability he can give his time and accept the work.

# Future scope:
* Connect customers with engineers(interior,structural,floor planning)
* Payment options
* legal actions
* rating for contractor
