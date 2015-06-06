The module system has been introduced to make it easier to control the **features** of your mission and have a **complete overview**.

# modules.sqf
The modules.sqf file controls which modules are enabled for the mission. To **add** a module **ADDMODULE(NAME)** is used and to **disable** a module you can simply put **`//`** in front of the **ADDMODULE** line. The **NAME** has to correspond with the modules **folder name**.

Example:

    //ADDMODULE("time sync");
    ADDMODULE("start text");
    ADDMODULE("safe spawn");

# Module structure
The modules are compiled and called in their own environments so there is no **danger** of addressing other **local variables**. The **name** of the module is dictated by the **folder name**. The module can contain **anything** but there are **2 files** in the module that have to follow the module **design convention**, the init.sqf and settings.sqf.

Module structure example:

    jip teleport
        - init.sqf
        - settings.sqf
        - teleportAction.sqf

### init.sqf
The init.sqf is the **start** of the module, from here **anything** is possible. But if the module has any **settings** then `#include "settings.sqf"` has to be put at the start of the file, so that the **settings** are included.

Example:

    #include "settings.sqf"
    
    if (!isDedicated) then {
        if (((leader player) distance player) >  LEADERDISTANCE) then {
    ...

### settings.sqf
If the module has any **settings** then the settings.sqf file must be made. Inside the settings.sqf file all **settings** have to be declared using `#define` so that the module doesn't take up unnecessary variable space. It is **important** to properly comment the settings so that the mission maker can **tweak** the module to his needs.

Example:

    // LEADERDISTANCE
    // On spawn, if your squad leader is further then LEADERDISTANCE away, you get the option to teleport to him.
    #define LEADERDISTANCE 200
    
    // SPAWNDISTANCE
    // If you move SPAWNDISTANCE away from your spawnpoint you loose the option to teleport.
    #define SPAWNDISTANCE 200