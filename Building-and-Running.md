# Building and Running the Drone Simulator
This page attempts to describe as accurately as possible how to build and run the drone simulator. There are a few shell scripts that help during the process.

## Building bundles
To build the bundles you go into the bundles folder and run the bundle.sh script.
```
cd bundles
./bundle.sh
```
In the bundles folder you now have 10 bundles. The next step is now to create the docker images.

## Building docker images
Now we go to the docker images folder and build the docker images. Since all the docker images are based on a base image containing Java and Felix, we need to build that one first. Then last we use docker-compose to build and run the other images at once.
```
cd ../docker_images/
./prepare_docker_images.sh
cd ../
docker-compose up --build
```

## Running the docker images
To run the docker images without rebuilding them, simply run the following command from the project root.
```
docker-composer up
```
This runs rabbitmq and the game engine. Next all you have to do is start the visualisation, which is not done in a docker container.

## Running the visualisation
We want to run the visualisation with the log level on warning. This will disable log messages on info level, which slow down the visualisation of the drones.
```
cd bundles
java -Dorg.ops4j.pax.logging.DefaultServiceLog.level=WARN -jar visualisation-0.1.jar 
```