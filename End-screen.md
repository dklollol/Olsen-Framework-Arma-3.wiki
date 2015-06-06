The end screen is showed when the mission has been completed based on the [customization\endConditions.sqf](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf).

# End scenario
The end screen comes up when **ENDMISSION(TEXT)** is called from the [customization\endConditions.sqf](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf).

You can use **`<br/>`** to make line breaks, just like pressing enter, in the end screen text.

Example: 

    ENDMISSION("BLUFOR WIN!");

# Setting up teams
The teams displayed on the end screen are configured in [customization\settings.sqf](https://github.com/dklollol/Olsen-Framework/wiki/settings.sqf) with **ADDPLAYABLETEAM(TEAM, NAME)** for **players** and **ADDAITEAM(TEAM, NAME)** for **ai's**. 

**TEAM** is the actual Arma 2 team ([west](http://community.bistudio.com/wiki/west), [east](http://community.bistudio.com/wiki/east), [resistance](http://community.bistudio.com/wiki/resistance), [civilian](http://community.bistudio.com/wiki/civilian)). 

**NAME** is the **framework name** for the team, that is displayed on the end screen.

Example:

    ADDPLAYABLETEAM(west, "USMC");
    
    ADDAITEAM(east, "VDV");
    
    ADDAITEAM(resistance, "PMC");
    
    ADDAITEAM(civilian, "Utes civilians");

# Tracking vehicles
To add **vehicles** or **static weapons** to be tracked by the end screen you use **[this, NAME, TEAM] call TRACKASSET** in the init of the unit on the editor. The **TEAM** has to corresponding with the **framework name** of the team. 

Example:

    [this, "Humvee M2", "USMC"] call TRACKASSET;

    [this, "UAZ DShKM", "VDV"] call TRACKASSET;

![End screen example](http://i40.tinypic.com/1rw2ft.png)