Circuit breaker:
---------------

Circuit breaker is used to develop fault tolerance systems.
Fault tolerance is also called as resillence systems.
fault tolerance means handling failure scenarios.

actual data is avail in db. If java appn communicate with db multiple times then appn performance will be decreased. so implement logic to get the data from Redis server. Redis is cache which is used to improve performance of the appn.

Scenario: If back end api is responsible to get data from redis cache. due to some problem redis cache is not working, then to handle this communicate with the db.

the process of handling failure scenarios is called fault tolerance system(resillence systems)
we can handle using try catch block as shown below

public Data getData(){
try{
//logic to get data from redis (main logic)
}
catcpublic Data getData(){
h(Exception e){
//logic to get data from db (fallback logic)
}
}

The above logic is not all recommended bcoz everytime redis logic will execute if it failed then db logic will execute.

Note: if redis server is down for 2 hrs, continuously requests are coming. try block executing and failing then fallback logic executing (it will increase execution time of program) hence it is not good solution to implement like this.

--> to handle this situation we will use 'Circuit Breaker'

-> using circuit breaker we can execute fallback logic when there is a failure in main logic

if main logic continuously fails 5 times then execute fallback logic for next 15mins or 30 mins or any

after 15 mins try to execute main logic for 5 requests, if it successful then execute main logic otherwise execute only fallback logic for next 15mins

