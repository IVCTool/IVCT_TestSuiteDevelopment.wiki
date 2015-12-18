# Hello World

## Country Concept

The idea behind the hello world program is that it represents a country with a population growing at a fixed rate. The country has an initial population which will increase by the fixed rate for each cycle of the program loop. At the end of each cycle, the program will announce the current population. The population value will be sent via an HLA updataAttributeValue request. A second functionality is that the hello world program will send a welcome message as a HLA sendInteraction with its name upon demand. The program has a fixed country name, a fixed growth rate and a fixed number of cycles. In a future version these should be made dynamically configurable.

## Test Cases

At the time of writing, two sample TCs exist for HelloWorld. Each TC
