The vehGear.sqf file is used to set the **inventory** of **vehicles**.

To **give** a vehicle a **custom loadout** you use **[this, "LOADOUT"] call FNC_VehicleGearScript**, in the **initialization field** of the vehicle, where **LOADOUT** is the **custom text name** of the loadout.

Example:

    [this, "HUMMVEE"] call FNC_VehicleGearScript;

![example](http://i42.tinypic.com/9gfpmv.png)

# Switch structure
The vehicle gear script uses a **case switch** to separate the vehicle loadouts. A **switch** basically takes an **input** and compares it to all the **cases** until it spots a match and executes the matched loadout. The **case switch** uses **custom text names** to differentiate the loadouts.

Example: _LOADOUT is not valid code._

    switch (_type) do {
        
        case "HUMMVEE": {
            LOADOUT
        };
        
        case "UAZ": {
            LOADOUT
        };
        
    };

# Making a vehicle loadout
When making a **vehicle loadout** there are **2 approaches**, to **clean out everything** already in the vehicle, or just to **add additional** equipment to whats already inside the vehicle. To **clear out** the inventory **CLEARCARGO** is used.

[All ACE classnames](http://browser.six-projects.net/cfg_weapons)

[All UO classnames](http://forums.unitedoperations.net/index.php/topic/18422-updated-uo-classlist/)

To **add magazines** use **ADDMAGAZINECARGO(MAGAZINE, AMMOUNT)**.

To **add weapons** use **ADDWEAPONCARGO(WEAPON, AMMOUNT)**.

**Clean out** example:

    case "UAZ": {

        CLEARCARGO;

        ADDWEAPONCARGO("ACE_AK74M_Kobra", 2);

        ADDMAGAZINECARGO("30Rnd_545x39_AK", 20);

    };

![example](http://s4.postimg.org/dwrsw0tkt/uaz.png)

**Add additional** example:

    case "HUMMVEE": {

        ADDWEAPONCARGO("ACE_M16A4_EOT", 3);

        ADDMAGAZINECARGO("ACE_30Rnd_556x45_S_Stanag", 20);

    };

![example](http://s16.postimg.org/504l27dwl/humvee.png)