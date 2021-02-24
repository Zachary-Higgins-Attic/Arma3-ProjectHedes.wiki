### Overview:

Function Name: HEDESServer_fnc_GetMissionArgProperties

Description: The purpose of this function is to extend the capabilities of the Project Hedes framework. Properties can be dynamically passed to functions based on the config (see below). While outside the scope of this document, it is important to note that the function these properties are passed to, must accept these parameters. This is the primary use case for this function and should be taken into consideration when building a mission config. This is considered a core functionality of the framework and typically does not need modified, but may be re-used in functions for custom scenarios.

Input: [config,propertyname]

Output: [array of properties]

***

### Example:
 
Config..
```
CfgClass
{
    property1 = "apple";
    property2 = "orange";
    property3 = "bannana";
    propertyarr[] = 
    {
        "property1",
        "property2",
        "property3",
    };
};
```

Function..
```
private _var = [configFile >> "CfgClass","propertyarr"] call HEDESServer_fnc_GetMissionArgProperties
// _var equals ["apple","orrange","bannana"];
```