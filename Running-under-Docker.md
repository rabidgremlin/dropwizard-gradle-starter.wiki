To run the app under Docker requires a few extra steps.

## Configure the app to accepts environment variables
To allow environment variables set on the container to be picked up by the Dropwizard app we need to make a few tweaks.

### Enable EnvironmentVariableSubstitutor

As detailed here: http://www.dropwizard.io/1.0.2/docs/manual/core.html#environment-variables

Import io.dropwizard.configuration.* and add the following code to the initialize() method of your Application class

```
bootstrap.setConfigurationSourceProvider(
                new SubstitutingSourceProvider(bootstrap.getConfigurationSourceProvider(),
                                                   new EnvironmentVariableSubstitutor(false)
                )
        );
```

### Update config file
Update the server.yml file to read:

```
template: ${TEMPLATE:-Hello, %s!}
defaultName: ${DEFAULT_NAME:-Stranger}
```

## Build the Docker image

### Create a Dockerfile
Create a file named Dockerfile in the root of the project:

```
FROM openjdk:8-jdk-alpine
COPY build/libs/dropwizard-gradle-starter-1.0.0-all.jar /usr/dropwizard-gradle-starter/
COPY src/main/yml/server.yml /usr/dropwizard-gradle-starter/server.yml
WORKDIR /usr/dropwizard-gradle-starter/

CMD ["java", "-jar","dropwizard-gradle-starter-1.0.0-all.jar","server","server.yml"]
```

### Build the image
Run the following command to build the image:

```
docker build -t dropwizard-gradle-starter .
```

## Run the Docker image
To run the image:

```
docker run -it --rm -p 8080:8080 -p 8081:8081 -e TEMPLATE="hiya, %s" dropwizard-gradle-starter
```

Note the -p option to map the ports and the use of the -e option to set the TEMPLATE environment variable to override the default template specified in the server.yml


