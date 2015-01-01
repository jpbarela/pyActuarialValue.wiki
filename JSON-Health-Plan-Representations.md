JSON is a way of the representing data that is commonly used for transferring data on the web. JSON objects are formed from key value pairs where the value can also be a composed of complex types like arrays or even other objects. 

This page describes the structure of JSON representing health plans that are currently accepted by the calculator as valid representations.

Currently the main object supports the following required keys:
1. moop : number

The following keys are optional
1. deductible : number
2. coinsurance : number
3. medical : object
4. drug : object

The medical and drug objects both allow the same keys:
1. deductible : number
2. coinsurance : number

A valid representation also requires either the deductible and coinsurance to be present on the main object or to be included on both the medical and drug objects.