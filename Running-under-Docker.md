To run the app under docker requires a few extra steps.

# Configure the app to accepts environment variables
To allow environment variables set on the container to be picked up by the Dropwizard app we need to make a few tweaks.

## Enable EnvironmentVariableSubstitutor

As detailed here: http://www.dropwizard.io/1.0.2/docs/manual/core.html#environment-variables

Import io.dropwizard.configuration.* and add the following code to the initialize() method of your Application class

```
bootstrap.setConfigurationSourceProvider(
                new SubstitutingSourceProvider(bootstrap.getConfigurationSourceProvider(),
                                                   new EnvironmentVariableSubstitutor(false)
                )
        );
```

## Update config file
Update the server.yml file to read:

```
template: ${TEMPLATE:-Hello, %s!}
defaultName: ${DEFAULT_NAME:-Stranger}
```

# Build Docker image

## Create Dockerfile
TBD

## Build image
TBD

# Run Docker Image
TBD

