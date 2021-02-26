### Overview:

Function Name: HEDESServer_fnc_AppendPlayerMissionObject

Description: This server side function is meant to extend the capabilities of the mission management framework. Objects and parameters that are instantiated at mission start, need to be tracked for cleanup and world management purposes. By default, it is designed to use the following global param: HEDESServer_Profile_PlayerMissionTracker, defined in ConfigFile >> "CfgHedesMissions" >> "playermissiontrackerglobal". The function itself is in the same config and defined in "appendplayermissionobjectfnc". 

This function also works in conjunction with "HEDESServer_fnc_SetPlayerMissionState", "HEDESServer_fnc_GetPlayerMissionState", and "HEDESServer_fnc_GetPlayerMissionName". Also defined in the same configuration area. See the respective functions wiki page to find their config values (or just use the config viewer in game with the server mod loaded).

!! ALL OBJECT NETID'S ARE CONVERTED BACK TO THEIR OBJECT TYPES. SO YOU CAN SEND A NETID, AND THE ACTUAL OBJECT WILL BE ADDED TO THE ARRAY.


**Input**: [_id, _missionvarstr, _objarray]

**Output**: nil

***

### Example:
 
Config..
```
CfgClass
{
    class CfgHedesMissions
    {
	playermissiontrackerglobal	= "HEDESServer_Profile_PlayerMissionTracker"; //  structure - [group,state,mission,objs,tasks]
	playermissionstatesetterfnc 	= "HEDESServer_fnc_SetPlayerMissionState";
	playermissionstategetterfnc 	= "HEDESServer_fnc_GetPlayerMissionState";
	playermissionnamegetterfnc 	= "HEDESServer_fnc_GetPlayerMissionName";
	appendplayermissionobjectfnc 	= "HEDESServer_fnc_AppendPlayerMissionObject";
    };
};
```

Function..
```
private _enemygroup = netID([getPos aPosition, east, 5] call BIS_fnc_spawnGroup);
private _enemygroup2 = netID([getPos aPosition, east, 5] call BIS_fnc_spawnGroup);
_enemygroup +_enemygroup2
[(netid group player),'HEDESServer_Profile_PlayerMissionTracker',[_enemygroup,_enemygroup2]] call HEDESServer_Profile_PlayerMissionTracker;

HEDESServer_Profile_PlayerMissionTracker select 0 select 3 //[Alpha1-1, Alpha2-1] (array of groups that were added to the tracker)
```