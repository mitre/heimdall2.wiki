# Creating a JSONIX mapping object

JSONIX has the capability of using the XML Schema as a mapping object for forward and reverse creation of data. Since JSON objects tend to be easiest to navigate in javascript, the XML Schema needs to be converted to a JSON object that is used for the JSONIX library as a Context.

1. Use the [map generation page](https://github.com/mitre/jsonix/wiki/Create-JSONIX-Mapping) found on the JSONIX wiki to generate the module factory file with the `-generateJsonSchema` flag to create an additional file used to create a type for marshalling/unmarshalling functions.
2. Access the resulting .js file.
3. Copy the object that is returned as a constant in a separate file.
4. Update naming conventions to conform to best practices.

# Use JSONIX mapping object

