# Hello World

## Country Concept

The idea behind the hello world program is that it represents a country with a population growing at a fixed rate. The country has an initial population which will increase by the fixed rate for each cycle of the program loop. At the end of each cycle, the program will announce the current population. The population value will be sent via an HLA updataAttributeValue request. A second functionality is that the hello world program will send a welcome message as a HLA sendInteraction with its name upon demand. The program has a fixed country name, a fixed growth rate and a fixed number of cycles. In a future version these should be made dynamically configurable.

## HLA Services

### Connect

This is an HLA service to register the federateAmbassador and callback model to the RTI.

### CreateFederationExecution

This is an HLA service to set the federation name and load the class model.

### JoinFederationExecution

This is an HLA service to set the federate's name and load the class model.

## Publish and Subscribe

The countries are implemented as HLA federates and take part in the _HelloWorld_ federation. All countries will publish and subscribe the following classes:

Interaction class

`Communication`

with the attribute:

`Message`

The sendInteraction call will send a text message in the Communication.Message parameter.

Object class

`Country`

with the attributes:

`Name`
`Population`

An object of the Country class is registered and is discovered by the subscribers of the Country class. The updateObjectAttributes call will send a country name in the Country.Name attribute and a HLAfloat32LE population value in the Country.Population attribute.

## Internal Logic

There are fixed initial values for population and population increase. The program has a loop with a fixed number of cycles. Within each cycle the population will increase by the population increase factor. The value of the population is then published by sending an updateObjectAttributes call. This will be repeated every second until the maximum number of cycles has been attained.

The federate also listens for interactions and upon receiving a Communication.Message interaction, it will send a Communication.Message interaction with the value:

`Hello World from <country name>`
