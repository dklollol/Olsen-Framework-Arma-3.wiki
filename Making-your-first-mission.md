[Did you read the introduction?](https://github.com/dklollol/Olsen-Framework/wiki#introduction)

# Part 1. Setting up mission

### Start by picking a map in the single player editor.
![image](http://i58.tinypic.com/10sceiu.png)

### Save the mission, at the moment the name does not matter.
![image](http://i57.tinypic.com/20usac1.png)

### Find the mission in %UserProfile%\Documents\ArmA 2\missions\
![image](http://i59.tinypic.com/14m9o92.png)

### [Download the framework](https://github.com/dklollol/Olsen-Framework/archive/master.zip) and add it to the mission. Dont overwrite mission.sqm.
![image](http://i61.tinypic.com/2r5dgqw.png)

# Part 2. Setting up the playable units

### Now that the framework is installed start by putting down the command element. Set them to playable and set special to none.
![image](http://i57.tinypic.com/1y6f4j.png)

### Write the description and setup the [gear script](https://github.com/dklollol/Olsen-Framework/wiki/gear.sqf) and [group name](https://github.com/dklollol/Olsen-Framework/wiki/Group%20names) and set the rank for each unit in the command element.
![image](http://i62.tinypic.com/v79jy0.png)

### Write their gear cases. _(Full gear script example)_

    #include "core\gearCore.sqf" //DO NOT REMOVE

    #define BASIC \
    ADDWEAPON("ACE_Map"); \
    ADDWEAPON("ItemWatch"); \
    ADDWEAPON("ItemCompass"); \
    ADDWEAPON("ACRE_PRC343"); \
    ADDWEAPON("ACE_Earplugs"); \
    PACKIFAK(1, 1, 0); \
    ADDMAGAZINES("ACE_Morphine", 1); \
    ADDMAGAZINES("ACE_Epinephrine", 1);

    switch (_type) do {
        case "CO": {
            BASIC;
            ADDWEAPON("ItemGPS");
            ADDWEAPON("ACE_Map_Tools");
            ADDWEAPON("Binocular");
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 4);
            ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
            ADDWEAPON("ACE_M4A1_C");
            ADDMAGAZINES("7Rnd_45ACP_1911", 2);
            ADDWEAPON("Colt1911");
            ADDMAGAZINES("SmokeShellGreen", 1);
            ADDMAGAZINES("SmokeShell", 1);
            ADDWEAPON("ACRE_PRC117F");
            ADDRUCKMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 4);
            ADDRUCKMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
            ADDRUCKMAGAZINES("SmokeShell", 1);
            ADDRUCKMAGAZINES("SmokeShellGreen", 1);
        };

        case "2IC": {
            BASIC;
            ADDWEAPON("ItemGPS");
            ADDWEAPON("ACE_Map_Tools");
            ADDWEAPON("Binocular");
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 4);
            ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
            ADDWEAPON("ACE_M4A1_C");
            ADDMAGAZINES("15Rnd_9x19_M9", 2);
            ADDWEAPON("M9");
            ADDMAGAZINES("SmokeShellGreen", 1);
            ADDMAGAZINES("SmokeShell", 1);
            ADDWEAPON("ACRE_PRC117F");
            ADDRUCKMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 4);
            ADDRUCKMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
            ADDRUCKMAGAZINES("SmokeShell", 1);
            ADDRUCKMAGAZINES("SmokeShellGreen", 1);
        };

        case "MEDIC": {
            BASIC;
            ADDMAGAZINES("ACE_Tourniquet", 1);
            ADDMAGAZINES("ACE_Medkit", 6);
            ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 8);
            ADDWEAPON("ACE_M16A4_EOT");
            ADDMAGAZINES("SmokeShell", 4);
            ADDWEAPON("ACE_Rucksack_MOLLE_Green_Medic");
            ADDRUCKMAGAZINES("ACE_Medkit", 6);
            ADDRUCKMAGAZINES("ACE_Epinephrine", 12);
            ADDRUCKMAGAZINES("ACE_Morphine", 12);
            ADDRUCKMAGAZINES("ACE_LargeBandage", 8);
            ADDRUCKMAGAZINES("ACE_Bandage", 16);
            ADDRUCKMAGAZINES("ACE_Tourniquet", 2);
        };
    };

### Create the first squad, with its squad leader and 1 fireteam.
![image](http://i60.tinypic.com/33cu14g.png)
![image](http://i57.tinypic.com/jl4hnr.png)
![image](http://i59.tinypic.com/1zgrgq9.png)

### Write their gear cases.

    case "SL": {
        BASIC;
        ADDWEAPON("ItemGPS");
        ADDWEAPON("ACE_Map_Tools");
        ADDWEAPON("Binocular");
        ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);
        ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
        ADDWEAPON("ACE_M16A4_EOT");
        ADDMAGAZINES("HandGrenade_West", 2);
        ADDMAGAZINES("SmokeShellGreen", 1);
        ADDMAGAZINES("SmokeShell", 1);
        ADDWEAPON("ACRE_PRC117F");
        ADDRUCKMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 4);
        ADDRUCKMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
        ADDRUCKMAGAZINES("SmokeShell", 1);
        ADDRUCKMAGAZINES("SmokeShellGreen", 1);
    };

    case "FL": {
        BASIC;
        ADDWEAPON("Binocular");
        ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);
        ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
        ADDMAGAZINES("1Rnd_HE_M203", 4);
        ADDWEAPON("ACE_M16A4_EOT_GL");
        ADDMAGAZINES("1Rnd_Smoke_M203", 2);
        ADDMAGAZINES("HandGrenade_West", 2);
        ADDMAGAZINES("SmokeShell", 2);
        ADDWEAPON("ACE_CharliePack");
        ADDRUCKMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 5);
        ADDRUCKMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
        ADDRUCKMAGAZINES("1Rnd_HE_M203", 12);
        ADDRUCKMAGAZINES("1Rnd_Smoke_M203", 6);
    };

    case "AT": {
        BASIC;
        ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 8);
        ADDWEAPON("ACE_M16A4_EOT");
        ADDMAGAZINES("HandGrenade_West", 2);
        ADDMAGAZINES("SmokeShell", 2);
        ADDWEAPON("ACE_CharliePack");
        ADDRUCKMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 6);
        ADDONBACKWEAPON("ACE_M136_CSRS");
    };
    
    case "AR": {
        BASIC;
        ADDWEAPON("ACE_SpareBarrel");
        ADDMAGAZINES("ACE_200Rnd_556x45_T_M249", 4);
        ADDWEAPON("ACE_M249_AIM");
        ADDMAGAZINES("HandGrenade_West", 2);
        ADDMAGAZINES("SmokeShell", 2);
        ADDWEAPON("ACE_CharliePack");
    };
    
    case "MARKSMAN": {
        BASIC;
        ADDWEAPON("Binocular");
        ADDMAGAZINES("20Rnd_762x51_DMR", 7);
        ADDMAGAZINES("ACE_20Rnd_762x51_T_DMR", 1);
        ADDWEAPON("DMR");
        ADDMAGAZINES("15Rnd_9x19_M9", 4);
        ADDWEAPON("M9");
        ADDMAGAZINES("HandGrenade_West", 2);
        ADDMAGAZINES("SmokeShell", 2);
        ADDWEAPON("ACE_CharliePack");
        ADDRUCKMAGAZINES("20Rnd_762x51_DMR", 5);
        ADDRUCKMAGAZINES("ACE_20Rnd_762x51_T_DMR", 1);
    };

### Copy the first fireteam to make the second fireteam and make them playable. Then link them to the squad leader, using the F2 group tool with drag and drop, in the right order.
![image](http://i61.tinypic.com/ht8tgm.png)
![image](http://i60.tinypic.com/4iztk3.png)
![image](http://i59.tinypic.com/161neq0.png)

### To finish the platoon make 2 copies of the squad and correct their group names and description and make them playable.
![image](http://i62.tinypic.com/15wmo7s.png)
![image](http://i60.tinypic.com/30rv7ys.png)

### At last you set the max players in the [description.ext](https://github.com/dklollol/Olsen-Framework/wiki/description.ext)

    maxPlayers = 30;

![image](http://i58.tinypic.com/9u0z0g.png)

# Part 3. Setting up the AI's

### Start by forming up your playable units.
![image](http://i60.tinypic.com/ftnbs2.png)

### Next put down the ai units.
![image](http://i62.tinypic.com/110km6t.jpg)

### Next is to add some assets but first we must customize the [team names](https://github.com/dklollol/Olsen-Framework/wiki/End%20screen#wiki-setting-up-teams). 

    ADDPLAYABLETEAM(west, "US Army");

    ADDAITEAM(east, "Russian Armed Forces");

![image](http://i60.tinypic.com/27y49ys.png)

### With the teams setup we can now add assets for [tracking](https://github.com/dklollol/Olsen-Framework/wiki/End%20screen#wiki-tracking-vehicles).

    [this, "BTR-70", "Russian Armed Forces"] call TRACKASSET;

![image](http://i57.tinypic.com/eqa3w3.png) 

### At last we will be adding a truck as a mission objective, to reference it in the end conditions we will call it TRUCK.

    [this, "Ural 4320 Fuel truck (Objective)", "Russian Armed Forces"] call TRACKASSET;

![image](http://i58.tinypic.com/30k8sjd.png)

### To demonstrate the [vehicle gear script](https://github.com/dklollol/Olsen-Framework/wiki/vehGear.sqf), we will use it to clear the cargo of the fuel truck.

    case "TRUCK": {
        CLEARCARGO;
    };

For the truck:

    [this, "TRUCK"] call VEHGEARSCRIPT;

![image](http://i61.tinypic.com/jtrs5h.png)

# Part 4. Writing the briefing

### Now that the scenario has been setup the [briefing](https://github.com/dklollol/Olsen-Framework/wiki/briefing.sqf) can be written.

    NEWTAB("Game Mastering") //This is shown for everyone
    This mission is not designed for game mastering and should only be manipulated for technical, administrative or diagnostic purposes.
    ENDTAB;

    NEWTAB("VI. Mission notes:") //This is shown for everyone
    Time limit: 45 minutes<br/>
    Olsen Framework V2.0
    ENDTAB;

    switch (side player) do { //Checks what team the player is on

    case west: { //If player is west he receives this briefing

    NEWTAB("V. Command & Signal:")
    Long Range Radio<br/>
    - Platoon 1: CH 1<br/>
    <br/>
    Short Range Radio<br/>
    - Section 1'1: CH 1<br/>
    - Section 1'2: CH 2<br/>
    - Section 1'3: CH 3<br/>
    - Section 1'6: CH 6
    ENDTAB;

    NEWTAB("IV. Service Support:")
    Due to issues with securing the MSR, there will be no support for the duration of this mission.
    ENDTAB;

    NEWTAB("III. Execution:")
    Mission execution is at commands discretion.
    ENDTAB;

    NEWTAB("II. Mission:")
    1. Clear Schlagte from enemy forces.
    2. Destroy the fuel truck parked inside Schlagte.
    ENDTAB;

    NEWTAB("B. Friendly Forces:")
    The friendly forces consists of a full platoon of US Army Light Infantry.
    ENDTAB;

    NEWTAB("A. Enemy Forces:")
    The enemy forces consists of a small platoon of well equipped Russian reservists ready for their first taste of action.
    ENDTAB;

    NEWTAB("I. Situation:")
    Operation SPARROW is fully underway and your platoon has been tasked with clearing Schlagte and destroying the fuel truck, to halt their mobilization across the frontline.
    ENDTAB;

    }; //End of west case

    }; //End of switch

# Part 5. Setting up the end conditions

### We start by making the first [end condition](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf) for the [destruction](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf#wiki-destruction-condition) of the fuel truck.

    if (!(alive TRUCK)) exitWith {
        ENDMISSION("The US Army have destroyed the fuel truck.");
    };

### Next we make a second [end condition](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf) for [clearing](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf#wiki-area-condition) Schlagte.

    AREAAICOUNT(east, RADIUS, OBJECT, _schlagte);

    if (_schlagte == 0) exitWith {
        ENDMISSION("The US Army have cleared the town of Schlagte.");
    };

### First we make an game logic called SCHLAGTE so that the mission knows from where to check.

    AREAAICOUNT(east, RADIUS, SCHLAGTE, _schlagte);

![image](http://i61.tinypic.com/1zlak4o.png)

### Next we use a trigger to estimate the RADIUS for the [end condition](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf), don't forget to remove the trigger afterwards.

    AREAAICOUNT(east, 200, SCHLAGTE, _schlagte);

![image](http://i58.tinypic.com/5wfpcz.png)

### Now we need to [link](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf#wiki-linking-conditions) the end conditions so that both have to be completed for the mission to end.

    if (!(alive TRUCK)) then {
        AREAAICOUNT(east, 200, SCHLAGTE, _schlagte);

        if (_schlagte == 0) exitWith {
            ENDMISSION("The US Army have cleared the town of Schlagte and destroyed the fuel truck.");
        };
    };

![image](http://i58.tinypic.com/70klsn.png)

### At last we add a casualty check at 70% to end the mission if everything goes horribly wrong.

    CASUALTYCHECK("US Army", _westCasualty);

    if (_westCasualty >= 70) exitWith {
        ENDMISSION("The US Army has retreated due to high casualties."); 
    };

![image](http://i60.tinypic.com/2hefzmq.png)

# Part 6. Finishing up the mission

### Now we decide what modules to use in the mission. In this case we don't need the radio scrambler, since its coop, and we don't want extended revive.

    // ADDMODULE("radio scrambler");

    // ADDMODULE("extended revive");

    ADDMODULE("time sync");

    ADDMODULE("start text");

    ADDMODULE("safe spawn");

    ADDMODULE("jip teleport");

### Next we correct the [time limit](https://github.com/dklollol/Olsen-Framework/wiki/settings.sqf) to match the briefing.

    timeLimit = 60 * 45; //Time limit in seconds - 60 seconds * 45 = 2700 seconds = 45 min

### Next we customize the modules\start text\settings.sqf of the start text module to fit the scenario.

    // AREA
    // Text displayed at the start showing what area of the map you spawned in.
    #define AREA "South of Schlagte"

    // MAP
    // Text displayed at the start showing what map your playing.
    #define MAP "Schwemlitz"

![image](http://i60.tinypic.com/2z8vz1f.png)

### For example if you wanted to make a mission with low visibility you would have to change the view distance in the [customization\settings.sqf](https://github.com/dklollol/Olsen-Framework/wiki/settings.sqf#wiki-view-distances).

    if (isServer) then {

        setViewDistance 1000; //View distance for the server (the ai's)

    };

    if (!isDedicated) then {

        setViewDistance 1000; //View distance for the player
        
        missionNamespace setVariable ["ace_viewdistance_limit", 1000]; //The limit the player can change his view distance to
        
    };

### Now we write the description for the mission and name the mission. Also remember to set the date and time of day.

    CO30_Fuel_on_fire_V1
    
    JIP, NO RESPAWN, 45 MIN LIMIT, TOWN ASSUALT, US VS RU

![image](http://i59.tinypic.com/2e34yt0.png)

### At last we rename the mission folder to the new mission name and now its ready to be exported to multiplayer.

![image](http://i61.tinypic.com/34o520w.png)

### You can download this test mission [here](https://dl.dropboxusercontent.com/u/3999976/CO30_Fuel_on_fire_V1.WL_Route191.rar) to assist you with using the guide.