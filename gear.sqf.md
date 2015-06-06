The gear.sqf file is used to set the **inventory** of **unit**.

To **give** a unit a **custom loadout** you use **[this, LOADOUT, GROUPNAME] call GEARSCRIPT**, in the **initialization field** of the unit, where **NAME** is the **custom text name** of the loadout and **GROUPNAME** is the [group name](https://github.com/dklollol/Olsen-Framework/wiki/Group%20names).

Example:

    [this, "SL", "1.1"] call GEARSCRIPT;

![example](http://i44.tinypic.com/2h7kygx.png)

# Switch structure
The gear script uses a **case switch** to separate the loadouts. A **switch** basically takes an **input** and compares it to all the **cases** until it spots a match and executes the matched loadout. The **case switch** uses **custom text names** to differentiate the loadouts.

Example: _LOADOUT is not valid code._

    switch (_type) do {
        
        case "SL": {
            LOADOUT
        };
        
        case "SNIPER": {
            LOADOUT
        };
        
    };

# Making a loadout
When making a **loadout** if you give the unit the **magazines** for the weapon, **before** giving him the **weapon**, he will spawn with the weapon **loaded**. Before packing a **backpack** you need to add the **backpack** first.

[All ACE classnames](http://browser.six-projects.net/cfg_weapons)

[All UO classnames](http://forums.unitedoperations.net/index.php/topic/18422-updated-uo-classlist/)

To **add weapons** use **ADDWEAPON(WEAPON)**.

To **add magazines** use **ADDMAGAZINES(MAGAZINE, AMOUNT)**.

To **add weapons** to the **backpack** use **ADDRUCKWEAPONS(WEAPON, AMOUNT)**.

To **add magazines** to the **backpack** use **ADDRUCKMAGAZINES(MAGAZINE, AMOUNT)**.

To **add a weapon** on the **ACE back slot** use **ADDONBACKWEAPON(WEAPON)**.

To **set the IFAK**, the **3 magical slots** above the binocular slot, use **PACKIFAK(SLOT1, SLOT2, SLOT3)**.

Example:

    case "SL": {

        PACKIFAK(1, 0, 1);

        ADDMAGAZINES("ACE_Morphine", 1);

        ADDWEAPON("ACE_Map");

        ADDWEAPON("Binocular");

        ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);

        ADDWEAPON("ACE_M16A4_EOT");

        ADDMAGAZINES("ACE_33Rnd_9x19_G18", 2);

        ADDWEAPON("ACE_Glock18");
        
        ADDWEAPON("ACE_CharliePack");
        
        ADDRUCKMAGAZINES("ACE_33Rnd_9x19_G18", 2);

        ADDRUCKWEAPONS("ACE_Glock18", 2);
        
        ADDONBACKWEAPON("ACE_M136_CSRS");

    };

![example](http://s30.postimg.org/t45hqogep/gear_inf.png)

# Defines
Using **defines** is a technique to **reduce the size** of your gear script and make it **smaller**. When ever **2 loadouts** have a minimum of **2 items in common** it is worth making a **define**. 

The format for using defines is **#define NAME \** where **NAME** is what the compiler will **match** on and **replace** with the code in the **define**. **Every line** inside a define has to **end** with **\** **except for the last line**. What **\** does is it tells the define to **include the next line**.

**Example**:

    switch (_type) do {
        case "SL": {
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);
            ADDMAGAZINES("HandGrenade_West", 1);
            ADDWEAPON("ACE_M16A4_EOT");
        };

        case "MEDIC": {
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);
            ADDMAGAZINES("HandGrenade_West", 1);
            ADDWEAPON("ACE_M4A1_C");
        };
    };

**Becomes**:

    #define STANAGFRAG \
    ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7); \
    ADDMAGAZINES("HandGrenade_West", 1);

    switch (_type) do {
        case "SL": {
            STANAGFRAG;
            ADDWEAPON("ACE_M16A4_EOT");
        };

        case "MEDIC": {
            STANAGFRAG;
            ADDWEAPON("ACE_M4A1_C");
        };
    };

# Dynamic defines
The more **powerful** thing about **defines** is that you can give them **parameters** like a normal function. It is **just like before** but the **parameters** are written like this: **#define NAME(PARAMETER1, PARAMETER2, PARAMETER3, ... )**.

**Example**:

    switch (_type) do {
        case "SL": {
            ADDWEAPON("Binocular");
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);
            ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
            ADDWEAPON("ACE_M16A4_EOT");
            ADDMAGAZINES("HandGrenade_West", 2);
            ADDMAGAZINES("SmokeShellGreen", 1);
            ADDMAGAZINES("SmokeShell", 1);
            ADDWEAPON("ACRE_PRC117F");
        };

        case "FL": {
            ADDWEAPON("Binocular");
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);
            ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
            ADDMAGAZINES("1Rnd_HE_M203", 4);
            ADDWEAPON("ACE_M16A4_EOT_GL");
            ADDMAGAZINES("1Rnd_Smoke_M203", 2);
            ADDMAGAZINES("HandGrenade_West", 2);
            ADDMAGAZINES("SmokeShell", 2);
            ADDWEAPON("ACE_CharliePack");
        };
        
        case "LAT": {
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 8);
            ADDWEAPON("ACE_M16A4_EOT");
            ADDMAGAZINES("HandGrenade_West", 2);
            ADDMAGAZINES("SmokeShell", 2);
            ADDWEAPON("ACE_CharliePack");
            ADDONBACKWEAPON("ACE_M136_CSRS");
        };    
    };

**Becomes**:

    #define USMCGEAR(STANAG, TRACER, FRAG, WHITE, GREEN) \
    ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", STANAG); \
    ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", TRACER); \
    ADDMAGAZINES("HandGrenade_West", FRAG); \
    ADDMAGAZINES("SmokeShell", WHITE); \
    ADDMAGAZINES("SmokeShellGreen", GREEN);

    switch (_type) do {
        case "SL": {
            USMCGEAR(7, 1, 2, 1, 1);
            ADDWEAPON("Binocular");
            ADDWEAPON("ACE_M16A4_EOT");
            ADDWEAPON("ACRE_PRC117F");
        };
        
        case "FL": {
            USMCGEAR(7, 1, 2, 2, 0);
            ADDWEAPON("Binocular");
            ADDMAGAZINES("1Rnd_HE_M203", 4);
            ADDWEAPON("ACE_M16A4_EOT_GL");
            ADDMAGAZINES("1Rnd_Smoke_M203", 2);
            ADDWEAPON("ACE_CharliePack");
        };

        case "LAT": {
            USMCGEAR(8, 0, 2, 2, 0);
            ADDWEAPON("ACE_M16A4_EOT");
            ADDWEAPON("ACE_CharliePack");
            ADDONBACKWEAPON("ACE_M136_CSRS");
        };
    };