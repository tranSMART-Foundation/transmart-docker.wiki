An introduction to outstanding issues in the current docker images

## Issues

### inter-container communication

The transmart-db (postgres database) container exposes port 5432 to the host. Connecting to this port works from a host session:

`% psql -d transmart -p 5432 -h localhost -U biomart_user -W`

`Password: <biomart_user>`

But connecting from another container fails.

From transmart-app (tomcat) it fails to find host jdbc:postgresql://tmdb:5432/transmart as defined in transmart-app/Datasource.groovy

When transmart-load was defined as part of the docker container network that also failed to connect to host tmdb

`% docker-compose run tmload psql -d transmart -p 5432 -h localhost -U biomart_user -W`

`Password: <biomart_user>`

As a workaround transmart-load (tmload) is currently defined on the 'host' network, using the host exposed port 5432 to talk to the the postgresql database.