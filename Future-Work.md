The following need to be implemented for the application to be production ready:

* Check with DB if the offer exists before trying to cancel it
* Improve validation of POST/PUT requests
* Improve integration tests
* Create endpoint for editing offer metadata
* Send SNS if offer is about to expire
* Create Swagger documentation, update schema URLs
* Send application metrics using Kamon to StatsD, then Graphite
* Send system metrics using collectd to Graphite
* Send logs using logstash to StatsD, then Graphite. Index the logs using ElasticSearch
* Expose the logs in Kibana
* Expose the Graphite metrics in Grafana
* Use Enums for condition, currency, and category
* Create separate table for condition, currency, and category and link to offers table using their ID