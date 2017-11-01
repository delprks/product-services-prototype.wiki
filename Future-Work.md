The following need to be implemented for the application to be production ready:

* Check with DB if the offer exists before trying to cancel it
* Improve validation of POST/PUT requests
* Improve integration tests
* Create endpoint for editing offer metadata
* Send SNS if offer is about to expire
* Create Swagger documentation, update schema URLs