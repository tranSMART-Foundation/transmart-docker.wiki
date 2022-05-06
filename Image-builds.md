A script in the docker-build directory is included to generate the images from Dockerfiles.

##  To generate all images:

`% cd docker-build`
`% ./docker-all.sh`

To generate a single image, add to the docker-all.sh command line: app|db|load|rserve|solr

## To update the images on hub.docker.com

docker 