<h1 align='center'>ETL DroneSense</h1>

<p align='center'>Bring DroneSense Drone Locations into the TAK System</p>

## Setup

1. Log into the DroneSense web viewer, select the admin tool, and open the 'integrations' tab.
2. Select the 'API Keys' option, and create a new API key. Set a name and expiration date, and enable the integration, video, and allow all missions. Then provide the key to your CloudTAK administrator to set up the integation.<img width="1935" height="956" alt="DroneSense Settings" src="https://github.com/user-attachments/assets/0d6d8b22-9346-45c6-8b6c-4b9b23a9d3ac" />

3. A partner key is also required, which is used by all integrations with a particular CloudTAK instance. For Colorado a partner key has already been generated, for other TAK programs this is only required when the first integration with a program is made, subsequent integrations can reuse the key.

## Development

DFPC provided Lambda ETLs are currently all written in [NodeJS](https://nodejs.org/en) through the use of a AWS Lambda optimized
Docker container. Documentation for the Dockerfile can be found in the [AWS Help Center](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)

```sh
npm install
```

Add a .env file in the root directory that gives the ETL script the necessary variables to communicate with a local ETL server.
When the ETL is deployed the `ETL_API` and `ETL_LAYER` variables will be provided by the Lambda Environment

```json
{
    "ETL_API": "http://localhost:5001",
    "ETL_LAYER": "19"
}
```

To run the task, ensure the local [CloudTAK](https://github.com/dfpc-coe/CloudTAK/) server is running and then run with typescript runtime
or build to JS and run natively with node

```
ts-node task.ts
```

```
npm run build
cp .env dist/
node dist/task.js
```

### Deployment

Deployment into the CloudTAK environment for configuration is done via automatic releases to the DFPC AWS environment.

Github actions will build and push docker releases on every version tag which can then be automatically configured via the
CloudTAK API.

Non-DFPC users will need to setup their own docker => ECS build system via something like Github Actions or AWS Codebuild.


