[Did you read the introduction?](https://github.com/dklollol/Olsen-Framework/wiki#introduction)

# Part 1. Setting up mission

### Create a new multiplayer game, select an island and open it in the editor.
![image](http://i.imgur.com/fbUEO9y.png)

### Save the mission, at the moment the name does not matter.
![image](http://i.imgur.com/Yl1gDUo.png)

### Find the mission in %UserProfile%\Documents\ArmA 3\MPMissions\
![image](http://i.imgur.com/n6TgeHk.png)

### [Download the framework](https://github.com/dklollol/Olsen-Framework-Arma-3/releases) and add it to the mission folder.
![image](http://i.imgur.com/NIINLi4.png)

# Part 2. Setting up the playable units

### Now that the framework is installed start by putting down the command element. Set them to playable and set special to none.
![image](http://i.imgur.com/7IIlw2s.png)

### Write the description and setup the [[gear script|gear.sqf]] and [[group name|group names]] and set the rank for each unit in the command element.
![image](http://i.imgur.com/NNXfLZM.png)

### Write their gear cases. _(Full gear script example)_

    #include "core\gearCore.sqf" //DO NOT REMOVE

    _unit call FNC_RemoveAllGear;

    ["U_B_CombatUniform_mcam"] call FNC_AddItem;
    ["H_HelmetB_black"] call FNC_AddItem;

    ["NVGoggles"] call FNC_AddItem;
    ["ItemCompass"] call FNC_AddItem;
    ["ItemWatch"] call FNC_AddItem;
    ["ItemMap"] call FNC_AddItem;

    switch (_type) do {
        case "CO": {
            ["V_PlateCarrier3_rgr"] call FNC_AddItem;
            ["B_Kitbag_mcamo"] call FNC_AddItem;

            ["11Rnd_45ACP_Mag", 3, "uniform"] call FNC_AddItem;

            ["ACRE_PRC148", 1, "vest"] call FNC_AddItem;
            ["30Rnd_65x39_caseless_mag", 8, "vest"] call FNC_AddItem;
            ["SmokeShell", 2, "vest"] call FNC_AddItem;
            ["HandGrenade", 2, "vest"] call FNC_AddItem;

            ["30Rnd_65x39_caseless_mag_Tracer", 3, "backpack"] call FNC_AddItem;
            ["30Rnd_65x39_caseless_mag", 3, "backpack"] call FNC_AddItem;
            ["FlareWhite_F", 2, "backpack"] call FNC_AddItem;
            ["SmokeShellRed", 2, "backpack"] call FNC_AddItem;
            ["SmokeShellGreen", 2, "backpack"] call FNC_AddItem;
            ["Chemlight_green", 5, "backpack"] call FNC_AddItem;
            ["Chemlight_red", 5, "backpack"] call FNC_AddItem;
            ["ACE_morphine", 1, "uniform"] call FNC_AddItem;

            ["Rangefinder"] call FNC_AddItem;

            ["arifle_MX_Hamr_pointer_F"] call FNC_AddItem;
            ["hgun_Pistol_heavy_01_MRD_F"] call FNC_AddItem;
        };

        case "2IC": {
            ["V_PlateCarrier2_rgr"] call FNC_AddItem;
            ["B_Kitbag_mcamo"] call FNC_AddItem;

            ["30Rnd_65x39_caseless_mag", 8, "vest"] call FNC_AddItem;
            ["SmokeShell", 2, "vest"] call FNC_AddItem;
            ["HandGrenade", 2, "vest"] call FNC_AddItem;

            ["30Rnd_65x39_caseless_mag_Tracer", 2, "backpack"] call FNC_AddItem;
            ["30Rnd_65x39_caseless_mag", 3, "backpack"] call FNC_AddItem;
            ["SmokeShellRed", 1, "backpack"] call FNC_AddItem;
            ["SmokeShellGreen", 1, "backpack"] call FNC_AddItem;
            ["Chemlight_green", 2, "backpack"] call FNC_AddItem;
            ["Chemlight_red", 2, "backpack"] call FNC_AddItem;
            ["ACE_morphine", 1, "uniform"] call FNC_AddItem;

            ["Binocular"] call FNC_AddItem;

            ["arifle_MX_Hamr_pointer_F"] call FNC_AddItem;
        };

        case "MEDIC": {
            ["V_PlateCarrier3_rgr"] call FNC_AddItem;
            ["B_Carryall_mcamo"] call FNC_AddItem;

            ["30Rnd_65x39_caseless_mag", 8, "vest"] call FNC_AddItem;
            ["SmokeShell", 2, "vest"] call FNC_AddItem;
            ["HandGrenade", 2, "vest"] call FNC_AddItem;

            ["30Rnd_65x39_caseless_mag", 3, "backpack"] call FNC_AddItem;
            ["FlareWhite_F", 2, "backpack"] call FNC_AddItem;
            ["SmokeShellRed", 2, "backpack"] call FNC_AddItem;
            ["SmokeShellGreen", 2, "backpack"] call FNC_AddItem;
            ["Chemlight_green", 2, "backpack"] call FNC_AddItem;
            ["Chemlight_red", 2, "backpack"] call FNC_AddItem;

            ["ACE_fieldDressing", 10, "backpack"] call FNC_AddItem;
            ["ACE_packingBandage", 10, "backpack"] call FNC_AddItem;
            ["ACE_elasticBandage", 10, "backpack"] call FNC_AddItem;
            ["ACE_tourniquet", 5, "backpack"] call FNC_AddItem;
            ["ACE_morphine", 10, "backpack"] call FNC_AddItem;
            ["ACE_epinephrine", 10, "backpack"] call FNC_AddItem;
            ["ACE_salineIV_250", 3, "backpack"] call FNC_AddItem;
            ["ACE_quikclot", 5, "backpack"] call FNC_AddItem;

            ["arifle_MX_ACO_pointer_F"] call FNC_AddItem;
        };
    };

    ["ACRE_PRC343", 1, "uniform"] call FNC_AddItem;
    ["ACE_EarPlugs", 1, "uniform"] call FNC_AddItem;

    ["ACE_fieldDressing", 3, "uniform"] call FNC_AddItem;
    ["ACE_packingBandage", 1, "uniform"] call FNC_AddItem;
    ["ACE_elasticBandage", 1, "vest"] call FNC_AddItem;
    ["ACE_tourniquet", 1, "vest"] call FNC_AddItem;

### Create the first squad, with its squad leader and 1 fireteam.
![image](http://i.imgur.com/eVEGobW.png)
![image](http://i.imgur.com/RFJbf9i.png)
![image](http://i.imgur.com/3kP4y8L.png)

### Write their gear cases.

    case "SL": {
 		["V_PlateCarrier3_rgr"] call FNC_AddItem;
		["B_Kitbag_mcamo"] call FNC_AddItem;

		["11Rnd_45ACP_Mag", 3, "uniform"] call FNC_AddItem;

		["ACRE_PRC148", 1, "vest"] call FNC_AddItem;
		["30Rnd_65x39_caseless_mag", 8, "vest"] call FNC_AddItem;
		["SmokeShell", 2, "vest"] call FNC_AddItem;
		["HandGrenade", 2, "vest"] call FNC_AddItem;

		["30Rnd_65x39_caseless_mag_Tracer", 3, "backpack"] call FNC_AddItem;
		["30Rnd_65x39_caseless_mag", 3, "backpack"] call FNC_AddItem;
		["FlareWhite_F", 2, "backpack"] call FNC_AddItem;
		["SmokeShellRed", 2, "backpack"] call FNC_AddItem;
		["SmokeShellGreen", 2, "backpack"] call FNC_AddItem;
		["Chemlight_green", 5, "backpack"] call FNC_AddItem;
		["Chemlight_red", 5, "backpack"] call FNC_AddItem;
		["ACE_morphine", 1, "uniform"] call FNC_AddItem;

		["Rangefinder"] call FNC_AddItem;

		["arifle_MX_Hamr_pointer_F"] call FNC_AddItem;
		["hgun_Pistol_heavy_01_MRD_F"] call FNC_AddItem;
    };

    case "FL": {
 		["V_PlateCarrier2_rgr"] call FNC_AddItem;
		["B_Kitbag_mcamo"] call FNC_AddItem;

		["30Rnd_65x39_caseless_mag", 8, "vest"] call FNC_AddItem;
		["SmokeShell", 2, "vest"] call FNC_AddItem;
		["HandGrenade", 2, "vest"] call FNC_AddItem;

		["30Rnd_65x39_caseless_mag_Tracer", 2, "backpack"] call FNC_AddItem;
		["30Rnd_65x39_caseless_mag", 3, "backpack"] call FNC_AddItem;
		["SmokeShellRed", 1, "backpack"] call FNC_AddItem;
		["SmokeShellGreen", 1, "backpack"] call FNC_AddItem;
		["Chemlight_green", 2, "backpack"] call FNC_AddItem;
		["Chemlight_red", 2, "backpack"] call FNC_AddItem;
		["ACE_morphine", 1, "uniform"] call FNC_AddItem;

		["Binocular"] call FNC_AddItem;

		["arifle_MX_Hamr_pointer_F"] call FNC_AddItem;
    };

    case "AT": {
 		["V_PlateCarrier2_rgr"] call FNC_AddItem;

		["30Rnd_65x39_caseless_mag", 7, "vest"] call FNC_AddItem;
		["SmokeShell", 2, "vest"] call FNC_AddItem;
		["HandGrenade", 2, "vest"] call FNC_AddItem;

		["Chemlight_green", 2, "vest"] call FNC_AddItem;
		["Chemlight_red", 2, "vest"] call FNC_AddItem;

		["arifle_MX_ACO_pointer_F"] call FNC_AddItem;
		["launch_NLAW_F"] call FNC_AddItem;
    };
    
    case "AR": {
  		["V_PlateCarrier2_rgr"] call FNC_AddItem;
		["B_Kitbag_mcamo"] call FNC_AddItem;

		["200Rnd_65x39_cased_Box_Tracer", 1, "vest"] call FNC_AddItem;
		["SmokeShell", 2, "vest"] call FNC_AddItem;
		["HandGrenade", 2, "vest"] call FNC_AddItem;

		["200Rnd_65x39_cased_Box_Tracer", 1, "backpack"] call FNC_AddItem;
		["SmokeShellRed", 1, "backpack"] call FNC_AddItem;
		["SmokeShellGreen", 1, "backpack"] call FNC_AddItem;
		["Chemlight_green", 2, "backpack"] call FNC_AddItem;
		["Chemlight_red", 2, "backpack"] call FNC_AddItem;

		["LMG_Mk200_MRCO_F"] call FNC_AddItem;
		["bipod_01_F_blk"] call FNC_AddItem;
    };
    
    case "MARKSMAN": {
		["V_PlateCarrier2_rgr"] call FNC_AddItem;
		["B_Kitbag_mcamo"] call FNC_AddItem;

		["30Rnd_65x39_caseless_mag", 7, "vest"] call FNC_AddItem;
		["SmokeShell", 2, "vest"] call FNC_AddItem;
		["HandGrenade", 2, "vest"] call FNC_AddItem;

		["30Rnd_65x39_caseless_mag_Tracer", 2, "backpack"] call FNC_AddItem;
		["30Rnd_65x39_caseless_mag", 3, "backpack"] call FNC_AddItem;
		["SmokeShellRed", 1, "backpack"] call FNC_AddItem;
		["SmokeShellGreen", 1, "backpack"] call FNC_AddItem;
		["Chemlight_green", 2, "backpack"] call FNC_AddItem;
		["Chemlight_red", 2, "backpack"] call FNC_AddItem;

		["arifle_MXM_F"] call FNC_AddItem;
		["optic_Arco"] call FNC_AddItem;
		["acc_pointer_IR"] call FNC_AddItem;
		["bipod_01_F_blk"] call FNC_AddItem;
    };

### Add more units by copying the existing ones, this way you simply have to correct the gear types and group names.

### Set the max players in [[missionSettings.hpp]]

    maxPlayers = 30;

![image](http://i.imgur.com/wbyFFkR.png)

# Part 3. Setting up the AI's

### Put down the ai units.
![image](http://i.imgur.com/pEPvxFx.jpg)

### Next is to add some assets but first we must customize the [team names](https://github.com/dklollol/Olsen-Framework-Arma-3/wiki/End-screen#setting-up-teams). 

    [west, "NATO", "player"] call FNC_AddTeam;

    [east, "CSAT", "ai"] call FNC_AddTeam;

![image](http://i.imgur.com/fbwtscf.png)

### With the teams setup we can now add assets for [tracking](https://github.com/dklollol/Olsen-Framework-Arma-3/wiki/End-screen#tracking-vehicles).

    [this, "KamAZ Truck", "CSAT"] call FNC_TrackAsset;

![image](http://i.imgur.com/IFo7spo.png)

### At last we will be adding a truck as a mission objective, to reference it in the end conditions we will call it OBJECTIVE.

![image](http://i.imgur.com/FvcXGSq.png)

# Part 4. Writing the briefing

### Now that the scenario has been setup the [[briefing|briefing.sqf]].

    NEWTAB("Game Mastering") //This is shown for everyone
    This mission is not designed for game mastering and should only be manipulated for technical, administrative or diagnostic purposes.
    ENDTAB;

    NEWTAB("VI. Mission notes:") //This is shown for everyone
    Time limit: 45 minutes<br/>
    Olsen Framework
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
    1. Clear Agia Marina from enemy forces.
    2. Destroy the truck parked inside Agia Marina.
    ENDTAB;

    NEWTAB("B. Friendly Forces:")
    The friendly forces consists of a full platoon of NATO Light Infantry.
    ENDTAB;

    NEWTAB("A. Enemy Forces:")
    The enemy forces consists of a small platoon of well equipped CSAT reservists ready for their first taste of action.
    ENDTAB;

    NEWTAB("I. Situation:")
    Operation SPARROW is fully underway and your platoon has been tasked with clearing Agia Marina and destroying a truck, to halt their mobilization across the frontline.
    ENDTAB;

    }; //End of west case

    }; //End of switch

# Part 5. Setting up the end conditions

### We start by making the first [[end condition|endConditions.sqf]] for the [destruction](https://github.com/dklollol/Olsen-Framework-Arma-3/wiki/endConditions.sqf#destruction-condition) of the truck.

    if (!(alive OBJECTIVE)) exitWith {
        "The NATO forces have destroyed the fuel truck." call FNC_EndMission;
    };

### Next we make a second [[end condition|endConditions.sqf]] for eliminating CSAT forces.

    _eastCasualty = "CSAT" call FNC_CasualtyPercentage;

    if (_eastCasualty >= 95) exitWith {
        "The NATO forces have aliminated the CSAT forces." call FNC_EndMission;
    };

### At last we add a casualty check at 70% to end the mission if everything goes horribly wrong.

    _westCasualty = "NATO" call FNC_CasualtyPercentage;

    if (_westCasualty >= 70) exitWith {
        "NATO forces took too many casualties." call FNC_EndMission;
    };

# Part 6. Finishing up the mission

### Now we decide what modules to use in the mission.

    #include "start_text\root.sqf"
    #include "jip_teleport\root.sqf"
    #include "start_with_earplugs\root.sqf"

### Next we correct the [[time limit|settings.sqf]] to match the briefing.

    FW_TimeLimit = 45; //Time limit in minutes

### Next we customize the modules\start_text\settings.sqf of the start text module to fit the scenario.

    case west: { //If player is west he receives this message

		_startTextArray = [
			["TITLEQUOTE", "Agia Marina Assault"],
			["TEXT", "Stratis Airfield"],
			["DATETIME"]
		];

	}; //End of west case

![image](http://i.imgur.com/L19C3Iv.png)

### Now we write the description for the mission and name the mission. Also remember to set the date and time of day.

    CO30 Agia Marina Assault V1
    
    JIP, NO RESPAWN, 45 MIN LIMIT, TOWN ASSUALT, NATO vs CSAT

![image](http://i.imgur.com/by0gvOS.png)

### Rename the mission folder to the new mission name and now its ready to be exported to multiplayer.

    CO30_Agia_Marina_Assault_V1