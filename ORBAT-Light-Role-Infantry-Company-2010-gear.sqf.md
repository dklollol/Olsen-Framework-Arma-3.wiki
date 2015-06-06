	//Light Role Infantry Company (2010-Present).

	#include "core\gearCore.sqf" //DO NOT REMOVE

	#define BASIC \
	ADDWEAPON("ACE_Map"); \
	ADDWEAPON("ItemWatch"); \
	ADDWEAPON("ItemCompass"); \
	ADDWEAPON("ACRE_PRC343"); \
	ADDWEAPON("ACE_Earplugs"); \
	[_unit, 1, 1, 0] call ACE_fnc_PackIFAK; \
	ADDMAGAZINES("ACE_Morphine", 1); \
	ADDMAGAZINES("ACE_Epinephrine", 1); \
	ADDMAGAZINES("ACE_Bandage", 2); \
	ADDMAGAZINES("HandGrenade_West", 2); \
	ADDMAGAZINES("SmokeShellGreen", 1); \
	ADDMAGAZINES("SmokeShell", 1);

	#define STANDARDAMMO \
	ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 6); \
	ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);

	#define LEADER117 \
	ADDWEAPON("ACE_Map_Tools"); \
	ADDWEAPON("Binocular_Vector"); \
	ADDWEAPON("ACE_DAGR"); \
	ADDWEAPON("ACRE_PRC117F");

	#define LEADER148 \
	ADDWEAPON("ACE_Map_Tools"); \
	ADDWEAPON("Binocular_Vector"); \
	ADDWEAPON("ACE_DAGR"); \
	ADDWEAPON("ACRE_PRC148");

	#define DAYPACK \
	ADDRUCKMAGAZINES("100Rnd_762x51_m240", 1); \
	ADDRUCKMAGAZINES("200Rnd_556x45_M249", 1);

	#define NIGHT \
	ADDWEAPON("NVGoggles"); \
	ADDRUCKMAGAZINES("ACE_Knicklicht_B", 1); \
	ADDRUCKMAGAZINES("ACE_Knicklicht_G", 1); \
	ADDRUCKMAGAZINES("ACE_Knicklicht_R", 1); \
	ADDRUCKMAGAZINES("ACE_Knicklicht_Y", 1); \
	ADDRUCKMAGAZINES("ACE_Knicklicht_IR", 1);

	#define DAYBACK_MORTAR \
	ADDRUCKMAGAZINES("100Rnd_762x51_m240", 1); \
	ADDRUCKMAGAZINES("200Rnd_556x45_M249", 1); \
	ADDRUCKMAGAZINES("ACE_M224HE_CSWDM", 1); \
	ADDRUCKMAGAZINES("ACE_M224IL_CSWDM", 1);

	//Company Commander / Company 2IC / CSM / Platoon Commander / Platoon Sgt.
	switch (_type) do {
			case "XO": {
					BASIC;
					LEADER117;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2_acog");
			};

	//Section Commander
			case "SL": {
					BASIC;
					LEADER117;
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					DAYPACK;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2_acog");
					ADDWEAPON("ACE_M72A2");
			};

	//Section 2IC
			case "2IC": {
					BASIC;
					LEADER148;
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					DAYPACK;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2_susat");
					ADDWEAPON("ACE_M72A2");
			};

	//Signaler
			case "SIG": {
					BASIC;
					ADDWEAPON("ACRE_PRC117F");
					STANDARDAMMO;
					ADDWEAPON("ACE_Map_Tools");
					ADDWEAPON("ukf_L85A2_susat");
			};

	//Rifleman
			case "R": {
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					BASIC;
					DAYPACK;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2_susat");
					ADDWEAPON("ACE_M72A2");
			};

	//Rifleman (UGL)
			case "UGL": {
					BASIC;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2AG36_susat");
					ADDWEAPON("ACE_M72A2");
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					ADDMAGAZINES("1Rnd_HE_M203", 4);
					ADDRUCKMAGAZINES("1Rnd_HE_M203", 8);
					ADDRUCKMAGAZINES("1Rnd_Smoke_M203", 2);
					ADDRUCKMAGAZINES("1Rnd_SmokeRed_M203", 2);
					ADDRUCKMAGAZINES("1Rnd_HE_M203", 24);
			};

	//Rifleman (LSW)
			case "LSW": {
					BASIC;
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					DAYPACK;
					STANDARDAMMO;
					ADDWEAPON("ukf_L86A2LSW");
					ADDWEAPON("ACE_M72A2");
					ADDRUCKMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 6);
					ADDRUCKMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 2);
			};

	//Combat Medical Technician / Medic
			case "MED": {
					BASIC;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2K_susat");
					ADDWEAPON("ACE_Rucksack_MOLLE_DMARPAT_Medic");
					ADDRUCKMAGAZINES("ACE_Bandage", 24);
					ADDMAGAZINES("ACE_Bandage", 1);
					ADDRUCKMAGAZINES("ACE_LargeBandage", 24);
					ADDMAGAZINES("ACE_LargeBandage", 1);
					ADDRUCKMAGAZINES("ACE_Morphine", 24);
					ADDMAGAZINES("ACE_Morphine", 1);
					ADDRUCKMAGAZINES("ACE_Epinephrine", 24);
					ADDMAGAZINES("ACE_Epinephrine", 1);
					ADDRUCKMAGAZINES("ACE_Medkit", 12);
					ADDMAGAZINES("ACE_Medkit", 1);
					ADDRUCKMAGAZINES("ACE_Tourniquet", 2);
			};
					//UO_LoBo_Backpack_IDFM
					//usm_pack_alice_medic
					//usm_pack_m5_medic
					//ACE_CharliePack_Multicam
					//This guy is supose to shoot 7.62mm. but not able to give him that kind of round.

	//Light Machine Gunner
			case "LMG": {
					BASIC;
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					ADDWEAPON("ukf_lmg_SUSAT");
					ADDMAGAZINES("200Rnd_556x45_M249", 4);
					ADDRUCKMAGAZINES("200Rnd_556x45_M249", 1);
			};

	//Light Mortar Gunner
			case "60mmG": {
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					ADDRUCKMAGAZINES("ACE_M224HE_CSWDM", 4);
					ADDRUCKMAGAZINES("ACE_M224IL_CSWDM", 3);
					BASIC;
					STANDARDAMMO;
					ADDWEAPON("ace_arty_rangeTable_m224");
					ADDWEAPON("ukf_L85A2_susat");
					ADDWEAPON("ACE_M224Proxy");
			};

	//Light Mortar Assistant
			case "60mmA": {
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					ADDRUCKMAGAZINES("ACE_M224HE_CSWDM", 4);
					ADDRUCKMAGAZINES("ACE_M224IL_CSWDM", 4);
					BASIC;
					STANDARDAMMO;
					ADDWEAPON("ukf_L85A2_susat");
					ADDWEAPON("ACE_M224TripodProxy");
			};

	//General Purpose Machine Gunner
			case "GPMG": {
					BASIC;
					ADDWEAPON("ukf_gpmg");
					ADDMAGAZINES("100Rnd_762x51_m240", 5);
			};

	//Lead Scout
			case "LS": {
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					BASIC;
					DAYPACK;
					ADDWEAPON("ACE_HK417_Eotech_4x");
					ADDWEAPON("ACE_M72A2");
					ADDMAGAZINES("ACE_20Rnd_762x51_B_HK417", 6);
					ADDMAGAZINES("ACE_20Rnd_762x51_T_HK417", 2);
					ADDRUCKMAGAZINES("ACE_20Rnd_762x51_B_HK417", 2);
					ADDRUCKMAGAZINES("ACE_20Rnd_762x51_T_HK417", 2);
			};
	//there is sadly not any L129 in the modpack, so im using the Hk417 as it kinda looks the part, and is a 7,62mm round.

	//Platoon Marksman L129
			case "MM129": {
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					BASIC;
					DAYPACK;
					ADDWEAPON("ACE_HK417_leupold");
					ADDWEAPON("ACE_Map_Tools");
					ADDWEAPON("Binocular_Vector");
					ADDWEAPON("ACE_DAGR");
					ADDMAGAZINES("ACE_20Rnd_762x51_B_HK417", 6);
					ADDMAGAZINES("ACE_20Rnd_762x51_T_HK417", 2);
					ADDRUCKMAGAZINES("ACE_20Rnd_762x51_B_HK417", 2);
					ADDRUCKMAGAZINES("ACE_20Rnd_762x51_T_HK417", 2);
			};

	//Platoon Marksman L115
			case "MM115": {
					ADDONBACKWEAPON("ACE_CharliePack_Multicam");
					BASIC;
					ADDWEAPON("BAF_LRR_scoped");
					ADDWEAPON("ACE_Map_Tools");
					ADDWEAPON("Binocular_Vector");
					ADDWEAPON("ACE_DAGR");
					ADDMAGAZINES("5Rnd_86x70_L115A1", 7);
					ADDMAGAZINES("ACE_5Rnd_86x70_T_L115A1", 1);
					ADDRUCKMAGAZINES("5Rnd_86x70_L115A1", 2);
					ADDRUCKMAGAZINES("ACE_5Rnd_86x70_T_L115A1", 2);
			};
	// This guy is supose to have a daypack. but i just dont see why.
	};

	//ADDWEAPON("ukf_L85A2_acog");
	//ADDONBACKWEAPON("ukf_L85A2_acog");
	//ADDMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
	//ADDRUCKMAGAZINES("ACE_30Rnd_556x45_T_Stanag", 1);
	//ADDRUCKWEAPONS("ACE_CharliePack_Multicam");
	//add ACE_GlassesGasMask_US til biler