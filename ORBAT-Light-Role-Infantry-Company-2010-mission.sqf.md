	version=11;
	class Mission
	{
		addOns[]=
		{
			"acex_ru_men_naval",
			"utes",
			"CATracked",
			"CACharacters_BAF",
			"CAWheeled_D_BAF",
			"cawheeled_w_baf",
			"CATracked_BAF",
			"UO_UK85_APC",
			"CATracked_W_BAF",
			"CAAir_BAF",
			"caair_baf_ch_47f"
		};
		addOnsAuto[]=
		{
			"acex_ru_men_naval",
			"CACharacters_BAF",
			"CAWheeled_D_BAF",
			"cawheeled_w_baf",
			"CATracked_BAF",
			"UO_UK85_APC",
			"CATracked_W_BAF",
			"CAAir_BAF",
			"caair_baf_ch_47f",
			"utes"
		};
		randomSeed=5923405;
		class Intel
		{
			briefingName="British ORBAT";
			briefingDescription="Light Role Infantry Company (2010-Present).";
			startWeather=0;
			forecastWeather=0;
			year=2008;
			month=10;
			day=11;
			hour=12;
			minute=5;
		};
		class Groups
		{
			items=27;
			class Item0
			{
				side="EAST";
				class Vehicles
				{
					items=1;
					class Item0
					{
						position[]={4309.3286,27.123425,3634.3618};
						azimut=180;
						id=0;
						side="EAST";
						vehicle="ACE_RU_Soldier_D";
						leader=1;
						skill=0.2;
						ammo=0;
					};
				};
			};
			class Item1
			{
				side="WEST";
				class Vehicles
				{
					items=5;
					class Item0
					{
						position[]={3532.8462,18.969259,3563.0737};
						azimut=180;
						special="NONE";
						id=1;
						side="WEST";
						vehicle="BAF_Soldier_Officer_MTP";
						player="PLAY CDG";
						leader=1;
						rank="MAJOR";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Commander""] call GEARSCRIPT;";
						description="A Company HQ / Company Commander";
					};
					class Item1
					{
						position[]={3533.4473,18.96405,3563.5945};
						azimut=180;
						special="NONE";
						id=2;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Sergeant Major""] call GEARSCRIPT;";
						description="A Company HQ / Company Sergeant Major";
					};
					class Item2
					{
						position[]={3533.9712,18.959438,3564.0557};
						azimut=180;
						special="NONE";
						id=4;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Signaller""] call GEARSCRIPT;";
						description="A Company HQ / Company Signaller";
					};
					class Item3
					{
						position[]={3532.1707,18.964251,3563.5745};
						azimut=180;
						special="NONE";
						id=3;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="CAPTAIN";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company 2IC""] call GEARSCRIPT;";
						description="A Company HQ / Company 2IC";
					};
					class Item4
					{
						position[]={3531.6265,18.960192,3563.9802};
						azimut=180;
						special="NONE";
						id=5;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Signaller""] call GEARSCRIPT;";
						description="A Company HQ / Company Signaller";
					};
				};
			};
			class Item2
			{
				side="WEST";
				class Vehicles
				{
					items=7;
					class Item0
					{
						position[]={3502.8855,18.966167,3576.6169};
						azimut=180;
						special="NONE";
						id=6;
						side="WEST";
						vehicle="BAF_Soldier_Officer_MTP";
						player="PLAY CDG";
						leader=1;
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""1'0 / Platoon Commander""] call GEARSCRIPT;";
						description="1'0 / Platoon Commander";
					};
					class Item1
					{
						position[]={3503.4866,18.971375,3577.1377};
						azimut=180;
						special="NONE";
						id=7;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SIG"", ""1'0 / Platoon Signaller""] call GEARSCRIPT;";
						description="1'0 / Platoon Signaller";
					};
					class Item2
					{
						position[]={3500.3936,18.984556,3578.4558};
						azimut=180;
						special="NONE";
						id=11;
						side="WEST";
						vehicle="BAF_Soldier_EN_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""60mmG"", ""1'0 / Light Mortar Gunner""] call GEARSCRIPT;";
						description="1'0 / Light Mortar Gunner";
					};
					class Item3
					{
						position[]={3499.7368,18.989168,3578.9167};
						azimut=180;
						special="NONE";
						id=12;
						side="WEST";
						vehicle="BAF_Soldier_EN_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""60mmA"", ""1'0 / Light Mortar Assistant""] call GEARSCRIPT;";
						description="1'0 / Light Mortar Assistant";
					};
					class Item4
					{
						position[]={3502.21,18.971172,3577.1177};
						azimut=180;
						special="NONE";
						id=8;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""XO"", ""1'0 / Platoon Sergeant""] call GEARSCRIPT;";
						description="1'0 / Platoon Sergeant";
					};
					class Item5
					{
						position[]={3501.5913,18.975956,3577.5957};
						azimut=180;
						special="NONE";
						id=9;
						side="WEST";
						vehicle="BAF_Soldier_scout_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MM115"", ""1'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="1'0 / Platoon Marksman L115";
					};
					class Item6
					{
						position[]={3501.0076,18.980207,3578.021};
						azimut=180;
						special="NONE";
						id=10;
						side="WEST";
						vehicle="BAF_Soldier_Medic_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MED"", ""1'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="1'0 / Royal Army Medical Corps Medic";
					};
				};
			};
			class Item3
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3497.5859,19,3591.4209};
						azimut=180;
						special="NONE";
						id=13;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""1'1 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3498.2427,19,3591.929};
						azimut=180;
						special="NONE";
						id=14;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""1'1 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3498.9458,19,3592.4746};
						azimut=180;
						special="NONE";
						id=15;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""1'1 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3499.5669,19,3592.8923};
						azimut=180;
						special="NONE";
						id=16;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""1'1 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3496.8689,19,3591.8201};
						azimut=180;
						special="NONE";
						id=17;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""1'1 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3496.0667,19,3592.3962};
						azimut=180;
						special="NONE";
						id=18;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""1'1 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3495.2119,19,3592.8682};
						azimut=180;
						special="NONE";
						id=19;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""1'1 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3494.5442,19,3593.283};
						azimut=180;
						special="NONE";
						id=20;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""1'1 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item4
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3506.0056,19,3591.4236};
						azimut=180;
						special="NONE";
						id=21;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""1'2 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3506.574,19,3591.863};
						azimut=180;
						special="NONE";
						id=22;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""1'2 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3507.2751,19,3592.3977};
						azimut=180;
						special="NONE";
						id=23;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""1'2 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3507.9058,19,3592.8403};
						azimut=180;
						special="NONE";
						id=24;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""1'2 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3505.2854,19,3591.8169};
						azimut=180;
						special="NONE";
						id=25;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""1'2 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3504.4902,19,3592.3972};
						azimut=180;
						special="NONE";
						id=26;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""1'2 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3503.6289,19,3592.8718};
						azimut=180;
						special="NONE";
						id=27;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""1'2 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3502.9512,19,3593.2859};
						azimut=180;
						special="NONE";
						id=28;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""1'2 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item5
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3513.834,19,3591.4341};
						azimut=180;
						special="NONE";
						id=29;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""1'3 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3514.6191,19,3592.0171};
						azimut=180;
						special="NONE";
						id=30;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""1'3 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3515.2473,19,3592.5798};
						azimut=180;
						special="NONE";
						id=31;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""1'3 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3515.8577,19,3592.9946};
						azimut=180;
						special="NONE";
						id=32;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""1'3 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3513.1162,19,3591.8191};
						azimut=180;
						special="NONE";
						id=33;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""1'3 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3512.3032,19,3592.3923};
						azimut=180;
						special="NONE";
						id=34;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""1'3 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3511.4441,19,3592.8511};
						azimut=180;
						special="NONE";
						id=35;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""1'3 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3510.7495,19,3593.2512};
						azimut=180;
						special="NONE";
						id=36;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""1'3 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item6
			{
				side="WEST";
				class Vehicles
				{
					items=7;
					class Item0
					{
						position[]={3534.7156,18.966248,3576.625};
						azimut=180;
						special="NONE";
						id=37;
						side="WEST";
						vehicle="BAF_Soldier_Officer_MTP";
						player="PLAY CDG";
						leader=1;
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""2'0 / Platoon Commander""] call GEARSCRIPT;";
						description="2'0 / Platoon Commander";
					};
					class Item1
					{
						position[]={3535.3167,18.971455,3577.1458};
						azimut=180;
						special="NONE";
						id=38;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SIG"", ""2'0 / Platoon Signaller""] call GEARSCRIPT;";
						description="2'0 / Platoon Signaller";
					};
					class Item2
					{
						position[]={3532.2236,18.984638,3578.4639};
						azimut=180;
						special="NONE";
						id=42;
						side="WEST";
						vehicle="BAF_Soldier_EN_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""60mmG"", ""2'0 / Light Mortar Gunner""] call GEARSCRIPT;";
						description="2'0 / Light Mortar Gunner";
					};
					class Item3
					{
						position[]={3531.5669,18.989248,3578.9248};
						azimut=180;
						special="NONE";
						id=43;
						side="WEST";
						vehicle="BAF_Soldier_EN_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""60mmA"", ""2'0 / Light Mortar Assistant""] call GEARSCRIPT;";
						description="2'0 / Light Mortar Assistant";
					};
					class Item4
					{
						position[]={3534.04,18.971256,3577.1257};
						azimut=180;
						special="NONE";
						id=39;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""XO"", ""2'0 / Platoon Sergeant""] call GEARSCRIPT;";
						description="2'0 / Platoon Sergeant";
					};
					class Item5
					{
						position[]={3533.4214,18.976036,3577.6038};
						azimut=180;
						special="NONE";
						id=40;
						side="WEST";
						vehicle="BAF_Soldier_scout_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MM115"", ""2'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="2'0 / Platoon Marksman L115";
					};
					class Item6
					{
						position[]={3532.8376,18.980289,3578.0291};
						azimut=180;
						special="NONE";
						id=41;
						side="WEST";
						vehicle="BAF_Soldier_Medic_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MED"", ""2'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="2'0 / Royal Army Medical Corps Medic";
					};
				};
			};
			class Item7
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3530.4504,19,3591.4353};
						azimut=180;
						special="NONE";
						id=44;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""2'1 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3531.1077,19,3591.9431};
						azimut=180;
						special="NONE";
						id=45;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""2'1 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3531.8066,19,3592.4888};
						azimut=180;
						special="NONE";
						id=46;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""2'1 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3532.4316,19,3592.907};
						azimut=180;
						special="NONE";
						id=47;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""2'1 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3529.7349,19,3591.8347};
						azimut=180;
						special="NONE";
						id=48;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""2'1 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3528.929,19,3592.4099};
						azimut=180;
						special="NONE";
						id=49;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""2'1 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3528.0732,19,3592.8823};
						azimut=180;
						special="NONE";
						id=50;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""2'1 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3527.4084,19,3593.2976};
						azimut=180;
						special="NONE";
						id=51;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""2'1 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item8
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3538.3611,19,3591.4304};
						azimut=180;
						special="NONE";
						id=52;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""2'2 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3538.9299,19,3591.8687};
						azimut=180;
						special="NONE";
						id=53;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""2'2 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3539.6265,19,3592.4043};
						azimut=180;
						special="NONE";
						id=54;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""2'2 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3540.2576,19,3592.8472};
						azimut=180;
						special="NONE";
						id=55;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""2'2 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3537.6416,19,3591.8237};
						azimut=180;
						special="NONE";
						id=56;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""2'2 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3536.8413,19,3592.4038};
						azimut=180;
						special="NONE";
						id=57;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""2'2 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3535.9807,19,3592.8767};
						azimut=180;
						special="NONE";
						id=58;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""2'2 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3535.3071,19,3593.2922};
						azimut=180;
						special="NONE";
						id=59;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""2'2 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item9
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3545.6958,19,3591.4277};
						azimut=180;
						special="NONE";
						id=60;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""2'3 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3546.4773,19,3592.0107};
						azimut=180;
						special="NONE";
						id=61;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""2'3 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3547.105,19,3592.5728};
						azimut=180;
						special="NONE";
						id=62;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""2'3 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3547.7175,19,3592.9878};
						azimut=180;
						special="NONE";
						id=63;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""2'3 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3544.9775,19,3591.8115};
						azimut=180;
						special="NONE";
						id=64;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""2'3 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3544.1597,19,3592.3853};
						azimut=180;
						special="NONE";
						id=65;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""2'3 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3543.3027,19,3592.8447};
						azimut=180;
						special="NONE";
						id=66;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""2'3 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3542.6118,19,3593.2444};
						azimut=180;
						special="NONE";
						id=67;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""2'3 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item10
			{
				side="WEST";
				class Vehicles
				{
					items=7;
					class Item0
					{
						position[]={3561.3186,18.966213,3576.6216};
						azimut=180;
						special="NONE";
						id=68;
						side="WEST";
						vehicle="BAF_Soldier_Officer_MTP";
						player="PLAY CDG";
						leader=1;
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""3'0 / Platoon Commander""] call GEARSCRIPT;";
						description="3'0 / Platoon Commander";
					};
					class Item1
					{
						position[]={3561.9197,18.97142,3577.1423};
						azimut=180;
						special="NONE";
						id=69;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SIG"", ""3'0 / Platoon Signaller""] call GEARSCRIPT;";
						description="3'0 / Platoon Signaller";
					};
					class Item2
					{
						position[]={3558.8267,18.984602,3578.4604};
						azimut=180;
						special="NONE";
						id=73;
						side="WEST";
						vehicle="BAF_Soldier_EN_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""60mmG"", ""3'0 / Light Mortar Gunner""] call GEARSCRIPT;";
						description="3'0 / Light Mortar Gunner";
					};
					class Item3
					{
						position[]={3558.1699,18.989214,3578.9214};
						azimut=180;
						special="NONE";
						id=74;
						side="WEST";
						vehicle="BAF_Soldier_EN_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""60mmA"", ""3'0 / Light Mortar Assistant""] call GEARSCRIPT;";
						description="3'0 / Light Mortar Assistant";
					};
					class Item4
					{
						position[]={3560.6431,18.971222,3577.1223};
						azimut=180;
						special="NONE";
						id=70;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""XO"", ""3'0 / Platoon Sergeant""] call GEARSCRIPT;";
						description="3'0 / Platoon Sergeant";
					};
					class Item5
					{
						position[]={3560.0244,18.976002,3577.6003};
						azimut=180;
						special="NONE";
						id=71;
						side="WEST";
						vehicle="BAF_Soldier_scout_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MM115"", ""3'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="3'0 / Platoon Marksman L115";
					};
					class Item6
					{
						position[]={3559.4407,18.980257,3578.0256};
						azimut=180;
						special="NONE";
						id=72;
						side="WEST";
						vehicle="BAF_Soldier_Medic_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MED"", ""3'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="3'0 / Royal Army Medical Corps Medic";
					};
				};
			};
			class Item11
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3557.7302,19,3591.4229};
						azimut=180;
						special="NONE";
						id=75;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""3'1 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3558.3877,19,3591.9307};
						azimut=180;
						special="NONE";
						id=76;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""3'1 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3559.0911,19,3592.4766};
						azimut=180;
						special="NONE";
						id=77;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""3'1 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3559.7114,19,3592.894};
						azimut=180;
						special="NONE";
						id=78;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""3'1 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3557.0142,19,3591.8218};
						azimut=180;
						special="NONE";
						id=79;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""3'1 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3556.2102,19,3592.397};
						azimut=180;
						special="NONE";
						id=80;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""3'1 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3555.3567,19,3592.8706};
						azimut=180;
						special="NONE";
						id=81;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""3'1 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3554.688,19,3593.2842};
						azimut=180;
						special="NONE";
						id=82;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""3'1 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item12
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3565.001,19,3591.4238};
						azimut=180;
						special="NONE";
						id=83;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""3'2 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3565.5698,19,3591.864};
						azimut=180;
						special="NONE";
						id=84;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""3'2 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3566.2698,19,3592.3984};
						azimut=180;
						special="NONE";
						id=85;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""3'2 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3566.9026,19,3592.8408};
						azimut=180;
						special="NONE";
						id=86;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""3'2 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3564.2815,19,3591.8191};
						azimut=180;
						special="NONE";
						id=87;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""3'2 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3563.4836,19,3592.397};
						azimut=180;
						special="NONE";
						id=88;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""3'2 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3562.6252,19,3592.8721};
						azimut=180;
						special="NONE";
						id=89;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""3'2 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3561.9468,19,3593.2869};
						azimut=180;
						special="NONE";
						id=90;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""3'2 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item13
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3572.7646,19,3591.4187};
						azimut=180;
						special="NONE";
						id=91;
						side="WEST";
						vehicle="BAF_Soldier_SL_MTP";
						player="PLAY CDG";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""3'3 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3573.5518,19,3592.0022};
						azimut=180;
						special="NONE";
						id=92;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LS"", ""3'3 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3574.1787,19,3592.563};
						azimut=180;
						special="NONE";
						id=93;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""3'3 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3574.7878,19,3592.98};
						azimut=180;
						special="NONE";
						id=94;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LMG"", ""3'3 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3572.0476,19,3591.8022};
						azimut=180;
						special="NONE";
						id=95;
						side="WEST";
						vehicle="BAF_Soldier_TL_MTP";
						player="PLAY CDG";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""3'3 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3571.2349,19,3592.377};
						azimut=180;
						special="NONE";
						id=96;
						side="WEST";
						vehicle="BAF_Soldier_GL_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""UGL"", ""3'3 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3570.3755,19,3592.8352};
						azimut=180;
						special="NONE";
						id=97;
						side="WEST";
						vehicle="BAF_Soldier_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""LSW"", ""3'3 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3569.6799,19,3593.2371};
						azimut=180;
						special="NONE";
						id=98;
						side="WEST";
						vehicle="BAF_Soldier_MG_MTP";
						player="PLAY CDG";
						skill=0.2;
						init="[this, ""GPMG"", ""3'3 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item14
			{
				side="WEST";
				class Vehicles
				{
					items=5;
					class Item0
					{
						position[]={3653.7205,18.969135,3563.0862};
						azimut=180;
						special="NONE";
						id=99;
						side="WEST";
						vehicle="BAF_Soldier_Officer_DDPM";
						leader=1;
						rank="MAJOR";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Commander""] call GEARSCRIPT;";
						description="A Company HQ / Company Commander";
					};
					class Item1
					{
						position[]={3654.3215,18.963928,3563.6069};
						azimut=180;
						special="NONE";
						id=100;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Sergeant Major""] call GEARSCRIPT;";
						description="A Company HQ / Company Sergeant Major";
					};
					class Item2
					{
						position[]={3654.8455,18.959312,3564.0681};
						azimut=180;
						special="NONE";
						id=102;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Signaller""] call GEARSCRIPT;";
						description="A Company HQ / Company Signaller";
					};
					class Item3
					{
						position[]={3653.0449,18.964127,3563.5869};
						azimut=180;
						special="NONE";
						id=101;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="CAPTAIN";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company 2IC""] call GEARSCRIPT;";
						description="A Company HQ / Company 2IC";
					};
					class Item4
					{
						position[]={3652.5007,18.96007,3563.9927};
						azimut=180;
						special="NONE";
						id=103;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""XO"", ""A Company HQ / Company Signaller""] call GEARSCRIPT;";
						description="A Company HQ / Company Signaller";
					};
				};
			};
			class Item15
			{
				side="WEST";
				class Vehicles
				{
					items=7;
					class Item0
					{
						position[]={3623.8311,18.966351,3576.6355};
						azimut=180;
						special="NONE";
						id=104;
						side="WEST";
						vehicle="BAF_Soldier_Officer_DDPM";
						leader=1;
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""1'0 / Platoon Commander""] call GEARSCRIPT;";
						description="1'0 / Platoon Commander";
					};
					class Item1
					{
						position[]={3624.4321,18.971561,3577.1563};
						azimut=180;
						special="NONE";
						id=105;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SIG"", ""1'0 / Platoon Signaller""] call GEARSCRIPT;";
						description="1'0 / Platoon Signaller";
					};
					class Item2
					{
						position[]={3621.3391,18.984743,3578.4744};
						azimut=180;
						special="NONE";
						id=109;
						side="WEST";
						vehicle="BAF_Soldier_EN_DDPM";
						skill=0.2;
						init="[this, ""60mmG"", ""1'0 / Light Mortar Gunner""] call GEARSCRIPT;";
						description="1'0 / Light Mortar Gunner";
					};
					class Item3
					{
						position[]={3620.6824,18.989351,3578.9353};
						azimut=180;
						special="NONE";
						id=110;
						side="WEST";
						vehicle="BAF_Soldier_EN_DDPM";
						skill=0.2;
						init="[this, ""60mmA"", ""1'0 / Light Mortar Assistant""] call GEARSCRIPT;";
						description="1'0 / Light Mortar Assistant";
					};
					class Item4
					{
						position[]={3623.1555,18.971359,3577.1362};
						azimut=180;
						special="NONE";
						id=106;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""XO"", ""1'0 / Platoon Sergeant""] call GEARSCRIPT;";
						description="1'0 / Platoon Sergeant";
					};
					class Item5
					{
						position[]={3622.5369,18.976143,3577.6143};
						azimut=180;
						special="NONE";
						id=107;
						side="WEST";
						vehicle="BAF_Soldier_scout_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MM115"", ""1'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="1'0 / Platoon Marksman L115";
					};
					class Item6
					{
						position[]={3621.9531,18.980394,3578.0396};
						azimut=180;
						special="NONE";
						id=108;
						side="WEST";
						vehicle="BAF_Soldier_Medic_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MED"", ""1'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="1'0 / Royal Army Medical Corps Medic";
					};
				};
			};
			class Item16
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3618.3894,19,3591.4189};
						azimut=180;
						special="NONE";
						id=111;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""1'1 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3619.0532,19,3591.925};
						azimut=180;
						special="NONE";
						id=112;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""1'1 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3619.7505,19,3592.4722};
						azimut=180;
						special="NONE";
						id=113;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""1'1 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3620.3704,19,3592.8906};
						azimut=180;
						special="NONE";
						id=114;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""1'1 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="1'1 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3617.6807,19,3591.8157};
						azimut=180;
						special="NONE";
						id=115;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""1'1 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3616.8743,19,3592.3945};
						azimut=180;
						special="NONE";
						id=116;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""1'1 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3616.0149,19,3592.8647};
						azimut=180;
						special="NONE";
						id=117;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""1'1 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3615.3464,19,3593.2791};
						azimut=180;
						special="NONE";
						id=118;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""1'1 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="1'1 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item17
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3626.7913,19,3591.4194};
						azimut=180;
						special="NONE";
						id=119;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""1'2 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3627.3618,19,3591.8599};
						azimut=180;
						special="NONE";
						id=120;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""1'2 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3628.0564,19,3592.3943};
						azimut=180;
						special="NONE";
						id=121;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""1'2 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3628.686,19,3592.8374};
						azimut=180;
						special="NONE";
						id=122;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""1'2 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="1'2 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3626.0728,19,3591.8149};
						azimut=180;
						special="NONE";
						id=123;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""1'2 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3625.2717,19,3592.3936};
						azimut=180;
						special="NONE";
						id=124;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""1'2 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3624.4094,19,3592.8674};
						azimut=180;
						special="NONE";
						id=125;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""1'2 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3623.7361,19,3593.2839};
						azimut=180;
						special="NONE";
						id=126;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""1'2 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="1'2 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item18
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3634.5151,19,3591.4324};
						azimut=180;
						special="NONE";
						id=127;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""1'3 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3635.2961,19,3592.0129};
						azimut=180;
						special="NONE";
						id=128;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""1'3 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3635.9219,19,3592.5774};
						azimut=180;
						special="NONE";
						id=129;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""1'3 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3636.5361,19,3592.9917};
						azimut=180;
						special="NONE";
						id=130;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""1'3 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="1'3 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3633.7964,19,3591.8154};
						azimut=180;
						special="NONE";
						id=131;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""1'3 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3632.9778,19,3592.3894};
						azimut=180;
						special="NONE";
						id=132;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""1'3 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3632.1189,19,3592.8481};
						azimut=180;
						special="NONE";
						id=133;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""1'3 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3631.4282,19,3593.2488};
						azimut=180;
						special="NONE";
						id=134;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""1'3 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="1'3 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item19
			{
				side="WEST";
				class Vehicles
				{
					items=7;
					class Item0
					{
						position[]={3655.4463,18.966217,3576.6218};
						azimut=180;
						special="NONE";
						id=135;
						side="WEST";
						vehicle="BAF_Soldier_Officer_DDPM";
						leader=1;
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""2'0 / Platoon Commander""] call GEARSCRIPT;";
						description="2'0 / Platoon Commander";
					};
					class Item1
					{
						position[]={3656.0474,18.971424,3577.1426};
						azimut=180;
						special="NONE";
						id=136;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SIG"", ""2'0 / Platoon Signaller""] call GEARSCRIPT;";
						description="2'0 / Platoon Signaller";
					};
					class Item2
					{
						position[]={3652.9543,18.984606,3578.4607};
						azimut=180;
						special="NONE";
						id=140;
						side="WEST";
						vehicle="BAF_Soldier_EN_DDPM";
						skill=0.2;
						init="[this, ""60mmG"", ""2'0 / Light Mortar Gunner""] call GEARSCRIPT;";
						description="2'0 / Light Mortar Gunner";
					};
					class Item3
					{
						position[]={3652.2976,18.989218,3578.9216};
						azimut=180;
						special="NONE";
						id=141;
						side="WEST";
						vehicle="BAF_Soldier_EN_DDPM";
						skill=0.2;
						init="[this, ""60mmA"", ""2'0 / Light Mortar Assistant""] call GEARSCRIPT;";
						description="2'0 / Light Mortar Assistant";
					};
					class Item4
					{
						position[]={3654.7708,18.971222,3577.1226};
						azimut=180;
						special="NONE";
						id=137;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""XO"", ""2'0 / Platoon Sergeant""] call GEARSCRIPT;";
						description="2'0 / Platoon Sergeant";
					};
					class Item5
					{
						position[]={3654.1521,18.976006,3577.6006};
						azimut=180;
						special="NONE";
						id=138;
						side="WEST";
						vehicle="BAF_Soldier_scout_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MM115"", ""2'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="2'0 / Platoon Marksman L115";
					};
					class Item6
					{
						position[]={3653.5684,18.980257,3578.0259};
						azimut=180;
						special="NONE";
						id=139;
						side="WEST";
						vehicle="BAF_Soldier_Medic_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MED"", ""2'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="2'0 / Royal Army Medical Corps Medic";
					};
				};
			};
			class Item20
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3651.2319,19,3591.4253};
						azimut=180;
						special="NONE";
						id=142;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""2'1 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3651.8882,19,3591.9338};
						azimut=180;
						special="NONE";
						id=143;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""2'1 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3652.5911,19,3592.4783};
						azimut=180;
						special="NONE";
						id=144;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""2'1 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3653.2119,19,3592.8958};
						azimut=180;
						special="NONE";
						id=145;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""2'1 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="2'1 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3650.5144,19,3591.823};
						azimut=180;
						special="NONE";
						id=146;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""2'1 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3649.7144,19,3592.3999};
						azimut=180;
						special="NONE";
						id=147;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""2'1 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3648.8569,19,3592.8716};
						azimut=180;
						special="NONE";
						id=148;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""2'1 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3648.1895,19,3593.2866};
						azimut=180;
						special="NONE";
						id=149;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""2'1 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="2'1 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item21
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3659.0303,19,3591.4268};
						azimut=180;
						special="NONE";
						id=150;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""2'2 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3659.5972,19,3591.8657};
						azimut=180;
						special="NONE";
						id=151;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""2'2 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3660.3279,19,3592.4768};
						azimut=180;
						special="NONE";
						id=152;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""2'2 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3660.96,19,3592.9197};
						azimut=180;
						special="NONE";
						id=153;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""2'2 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="2'2 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3658.3096,19,3591.822};
						azimut=180;
						special="NONE";
						id=154;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""2'2 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3657.5132,19,3592.4004};
						azimut=180;
						special="NONE";
						id=155;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""2'2 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3656.6531,19,3592.8752};
						azimut=180;
						special="NONE";
						id=156;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""2'2 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3655.9749,19,3593.2896};
						azimut=180;
						special="NONE";
						id=157;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""2'2 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="2'2 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item22
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3666.4849,19,3591.417};
						azimut=180;
						special="NONE";
						id=158;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""2'3 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3667.2666,19,3591.9995};
						azimut=180;
						special="NONE";
						id=159;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""2'3 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3667.8965,19,3592.5632};
						azimut=180;
						special="NONE";
						id=160;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""2'3 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3668.5076,19,3592.9766};
						azimut=180;
						special="NONE";
						id=161;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""2'3 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="2'3 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3665.7659,19,3591.8013};
						azimut=180;
						special="NONE";
						id=162;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""2'3 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3664.9526,19,3592.374};
						azimut=180;
						special="NONE";
						id=163;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""2'3 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3664.0947,19,3592.8342};
						azimut=180;
						special="NONE";
						id=164;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""2'3 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3663.4001,19,3593.2329};
						azimut=180;
						special="NONE";
						id=165;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""2'3 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="2'3 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item23
			{
				side="WEST";
				class Vehicles
				{
					items=7;
					class Item0
					{
						position[]={3682.1094,18.987354,3576.6262};
						azimut=180;
						special="NONE";
						id=166;
						side="WEST";
						vehicle="BAF_Soldier_Officer_DDPM";
						leader=1;
						rank="LIEUTENANT";
						skill=0.2;
						init="[this, ""XO"", ""3'0 / Platoon Commander""] call GEARSCRIPT;";
						description="3'0 / Platoon Commander";
					};
					class Item1
					{
						position[]={3682.7104,18.998575,3577.147};
						azimut=180;
						special="NONE";
						id=167;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SIG"", ""3'0 / Platoon Signaller""] call GEARSCRIPT;";
						description="3'0 / Platoon Signaller";
					};
					class Item2
					{
						position[]={3679.6174,18.984652,3578.4651};
						azimut=180;
						special="NONE";
						id=171;
						side="WEST";
						vehicle="BAF_Soldier_EN_DDPM";
						skill=0.2;
						init="[this, ""60mmG"", ""3'0 / Light Mortar Gunner""] call GEARSCRIPT;";
						description="3'0 / Light Mortar Gunner";
					};
					class Item3
					{
						position[]={3678.9607,18.98926,3578.926};
						azimut=180;
						special="NONE";
						id=172;
						side="WEST";
						vehicle="BAF_Soldier_EN_DDPM";
						skill=0.2;
						init="[this, ""60mmA"", ""3'0 / Light Mortar Assistant""] call GEARSCRIPT;";
						description="3'0 / Light Mortar Assistant";
					};
					class Item4
					{
						position[]={3681.4338,18.985609,3577.127};
						azimut=180;
						special="NONE";
						id=168;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""XO"", ""3'0 / Platoon Sergeant""] call GEARSCRIPT;";
						description="3'0 / Platoon Sergeant";
					};
					class Item5
					{
						position[]={3680.8152,18.9842,3577.605};
						azimut=180;
						special="NONE";
						id=169;
						side="WEST";
						vehicle="BAF_Soldier_scout_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MM115"", ""3'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="3'0 / Platoon Marksman L115";
					};
					class Item6
					{
						position[]={3680.2314,18.98262,3578.0303};
						azimut=180;
						special="NONE";
						id=170;
						side="WEST";
						vehicle="BAF_Soldier_Medic_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""MED"", ""3'0 / Platoon Marksman L115""] call GEARSCRIPT;";
						description="3'0 / Royal Army Medical Corps Medic";
					};
				};
			};
			class Item24
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3678.5266,19,3591.4285};
						azimut=180;
						special="NONE";
						id=173;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""3'1 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3679.188,19,3591.9355};
						azimut=180;
						special="NONE";
						id=174;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""3'1 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3679.8872,19,3592.4802};
						azimut=180;
						special="NONE";
						id=175;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""3'1 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3680.5078,19,3592.8994};
						azimut=180;
						special="NONE";
						id=176;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""3'1 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="3'1 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3677.814,19,3591.8254};
						azimut=180;
						special="NONE";
						id=177;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""3'1 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3677.01,19,3592.4023};
						azimut=180;
						special="NONE";
						id=178;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""3'1 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3676.1523,19,3592.8743};
						azimut=180;
						special="NONE";
						id=179;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""3'1 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3675.4844,19,3593.2891};
						azimut=180;
						special="NONE";
						id=180;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""3'1 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="3'1 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item25
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3685.7585,19,3591.4224};
						azimut=180;
						special="NONE";
						id=181;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""3'2 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3686.3315,19,3591.8616};
						azimut=180;
						special="NONE";
						id=182;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""3'2 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3687.0281,19,3592.396};
						azimut=180;
						special="NONE";
						id=183;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""3'2 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3687.6582,19,3592.8394};
						azimut=180;
						special="NONE";
						id=184;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""3'2 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="3'2 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3685.0427,19,3591.8154};
						azimut=180;
						special="NONE";
						id=185;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""3'2 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3684.2432,19,3592.3955};
						azimut=180;
						special="NONE";
						id=186;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""3'2 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3683.3816,19,3592.8694};
						azimut=180;
						special="NONE";
						id=187;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""3'2 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3682.7046,19,3593.2842};
						azimut=180;
						special="NONE";
						id=188;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""3'2 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="3'2 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
			class Item26
			{
				side="WEST";
				class Vehicles
				{
					items=8;
					class Item0
					{
						position[]={3693.5208,19,3591.4312};
						azimut=180;
						special="NONE";
						id=189;
						side="WEST";
						vehicle="BAF_Soldier_SL_DDPM";
						leader=1;
						rank="SERGEANT";
						skill=0.2;
						init="[this, ""SL"", ""3'3 / Charlie Fire Team / Section Commander""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Section Commander";
					};
					class Item1
					{
						position[]={3694.3027,19,3592.0139};
						azimut=180;
						special="NONE";
						id=190;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LS"", ""3'3 / Charlie Fire Team / Lead Scout""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Lead Scout";
					};
					class Item2
					{
						position[]={3694.9285,19,3592.5776};
						azimut=180;
						special="NONE";
						id=191;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""3'3 / Charlie Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Rifleman (UGL)";
					};
					class Item3
					{
						position[]={3695.5422,19,3592.9915};
						azimut=180;
						special="NONE";
						id=192;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""LMG"", ""3'3 / Charlie Fire Team / Light Machine Gunner""] call GEARSCRIPT;";
						description="3'3 / Charlie Fire Team / Light Machine Gunner";
					};
					class Item4
					{
						position[]={3692.802,19,3591.8159};
						azimut=180;
						special="NONE";
						id=193;
						side="WEST";
						vehicle="BAF_Soldier_TL_DDPM";
						rank="CORPORAL";
						skill=0.2;
						init="[this, ""2IC"", ""3'3 / Delta Fire Team / 2IC""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / 2IC";
					};
					class Item5
					{
						position[]={3691.9851,19,3592.3894};
						azimut=180;
						special="NONE";
						id=194;
						side="WEST";
						vehicle="BAF_Soldier_GL_DDPM";
						skill=0.2;
						init="[this, ""UGL"", ""3'3 / Delta Fire Team / Rifleman (UGL)""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / Rifleman (UGL)";
					};
					class Item6
					{
						position[]={3691.1262,19,3592.8479};
						azimut=180;
						special="NONE";
						id=195;
						side="WEST";
						vehicle="BAF_Soldier_DDPM";
						skill=0.2;
						init="[this, ""LSW"", ""3'3 / Delta Fire Team / Rifleman (LSW)""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / Rifleman (LSW)";
					};
					class Item7
					{
						position[]={3690.4363,19,3593.248};
						azimut=180;
						special="NONE";
						id=196;
						side="WEST";
						vehicle="BAF_Soldier_MG_DDPM";
						skill=0.2;
						init="[this, ""GPMG"", ""3'3 / Delta Fire Team / GPMG Gunner""] call GEARSCRIPT;";
						description="3'3 / Delta Fire Team / GPMG Gunner";
					};
				};
			};
		};
		class Vehicles
		{
			items=62;
			class Item0
			{
				position[]={3619.4001,19,3606.9724};
				azimut=180;
				id=197;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item1
			{
				position[]={3624.0054,19,3606.9727};
				azimut=180;
				id=198;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item2
			{
				position[]={3628.7935,19,3607.0266};
				azimut=180;
				id=199;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item3
			{
				position[]={3634.1621,19,3606.9727};
				azimut=180;
				id=200;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item4
			{
				position[]={3639.7512,19,3607.0168};
				azimut=180;
				id=201;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item5
			{
				position[]={3645.2258,19,3607.0161};
				azimut=180;
				id=202;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item6
			{
				position[]={3651.4348,19,3607.0171};
				azimut=180;
				id=203;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item7
			{
				position[]={3657.717,19,3606.989};
				azimut=180;
				id=204;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_D";
				leader=1;
				skill=0.60000002;
			};
			class Item8
			{
				position[]={3663.3286,19,3607.0076};
				azimut=180;
				id=205;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item9
			{
				position[]={3668.6128,19,3607.0234};
				azimut=180;
				id=206;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item10
			{
				position[]={3673.2485,19,3607.0168};
				azimut=180;
				id=207;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item11
			{
				position[]={3678.3589,19,3607.0193};
				azimut=180;
				id=208;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item12
			{
				position[]={3684.0925,19,3606.9866};
				azimut=180;
				id=209;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item13
			{
				position[]={3690.1553,19,3606.9951};
				azimut=180;
				id=210;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item14
			{
				position[]={3695.0674,19,3607.009};
				azimut=180;
				id=211;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item15
			{
				position[]={3700.2979,19,3606.7825};
				azimut=180;
				id=212;
				side="EMPTY";
				vehicle="BAF_Offroad_D";
				leader=1;
				skill=0.60000002;
			};
			class Item16
			{
				position[]={3705.1926,19,3606.8071};
				azimut=180;
				id=213;
				side="EMPTY";
				vehicle="BAF_Offroad_D";
				leader=1;
				skill=0.60000002;
			};
			class Item17
			{
				position[]={3614.1057,19,3606.8154};
				azimut=180;
				id=214;
				side="EMPTY";
				vehicle="BAF_Offroad_D";
				leader=1;
				skill=0.60000002;
			};
			class Item18
			{
				position[]={3608.8538,19,3606.8486};
				azimut=180;
				id=215;
				side="EMPTY";
				vehicle="BAF_Offroad_D";
				leader=1;
				skill=0.60000002;
			};
			class Item19
			{
				position[]={3487.23,19,3606.8394};
				azimut=180;
				id=216;
				side="EMPTY";
				vehicle="BAF_Offroad_W";
				leader=1;
				skill=0.60000002;
			};
			class Item20
			{
				position[]={3491.3584,19,3606.8347};
				azimut=180;
				id=217;
				side="EMPTY";
				vehicle="BAF_Offroad_W";
				leader=1;
				skill=0.60000002;
			};
			class Item21
			{
				position[]={3495.6221,19,3606.9922};
				azimut=180;
				id=218;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item22
			{
				position[]={3500.4368,19,3607};
				azimut=180;
				id=219;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item23
			{
				position[]={3505.1572,19,3607.0776};
				azimut=180;
				id=220;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item24
			{
				position[]={3510.6511,19,3607};
				azimut=180;
				id=221;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item25
			{
				position[]={3515.5259,19,3607};
				azimut=180;
				id=222;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item26
			{
				position[]={3520.6719,19,3607.0034};
				azimut=180;
				id=223;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item27
			{
				position[]={3525.585,19,3607};
				azimut=180;
				id=224;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item28
			{
				position[]={3531.0786,19,3607.0776};
				azimut=180;
				id=225;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item29
			{
				position[]={3535.3965,19,3607.0916};
				azimut=180;
				id=226;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item30
			{
				position[]={3540.0698,19,3607.0454};
				azimut=180;
				id=227;
				side="EMPTY";
				vehicle="BAF_Jackal2_GMG_W";
				leader=1;
				skill=0.60000002;
			};
			class Item31
			{
				position[]={3544.1396,19,3607.061};
				azimut=180;
				id=228;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item32
			{
				position[]={3548.5811,19,3606.9827};
				azimut=180;
				id=229;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item33
			{
				position[]={3553.0535,19,3607.0005};
				azimut=180;
				id=230;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item34
			{
				position[]={3557.4639,19,3607.0779};
				azimut=180;
				id=231;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item35
			{
				position[]={3562.1067,19,3607.031};
				azimut=180;
				id=232;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item36
			{
				position[]={3567.0898,19,3607.0315};
				azimut=180;
				id=233;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item37
			{
				position[]={3571.6389,19,3606.9517};
				azimut=180;
				id=234;
				side="EMPTY";
				vehicle="BAF_Jackal2_L2A1_W";
				leader=1;
				skill=0.60000002;
			};
			class Item38
			{
				position[]={3575.9802,19,3606.8445};
				azimut=180;
				id=235;
				side="EMPTY";
				vehicle="BAF_Offroad_W";
				leader=1;
				skill=0.60000002;
			};
			class Item39
			{
				position[]={3579.981,19,3606.8323};
				azimut=180;
				id=236;
				side="EMPTY";
				vehicle="BAF_Offroad_W";
				leader=1;
				skill=0.60000002;
			};
			class Item40
			{
				position[]={3616.1633,19,3628.4583};
				azimut=180;
				id=237;
				side="EMPTY";
				vehicle="BAF_FV510_D";
				leader=1;
				skill=0.60000002;
			};
			class Item41
			{
				position[]={3627.0596,19,3628.5066};
				azimut=180;
				id=238;
				side="EMPTY";
				vehicle="BAF_FV510_D";
				leader=1;
				skill=0.60000002;
			};
			class Item42
			{
				position[]={3683.1799,19,3626.9631};
				azimut=180;
				id=239;
				side="EMPTY";
				vehicle="UO_FV432_D";
				leader=1;
				skill=0.60000002;
			};
			class Item43
			{
				position[]={3689.884,19,3626.9707};
				azimut=180;
				id=240;
				side="EMPTY";
				vehicle="UO_FV432_D";
				leader=1;
				skill=0.60000002;
			};
			class Item44
			{
				position[]={3695.6733,19,3626.9917};
				azimut=180;
				id=241;
				side="EMPTY";
				vehicle="UO_FV432_D";
				leader=1;
				skill=0.60000002;
			};
			class Item45
			{
				position[]={3601.0991,19,3626.9558};
				azimut=180;
				id=242;
				side="EMPTY";
				vehicle="UO_FV432_BCVD";
				leader=1;
				skill=0.60000002;
			};
			class Item46
			{
				position[]={3596.7429,19,3626.946};
				azimut=180;
				id=243;
				side="EMPTY";
				vehicle="UO_FV432_BCVD";
				leader=1;
				skill=0.60000002;
			};
			class Item47
			{
				position[]={3574.2185,19,3627};
				azimut=180;
				id=244;
				side="EMPTY";
				vehicle="UO_FV432_W";
				leader=1;
				skill=0.60000002;
			};
			class Item48
			{
				position[]={3568.3904,19,3626.98};
				azimut=180;
				id=245;
				side="EMPTY";
				vehicle="UO_FV432_W";
				leader=1;
				skill=0.60000002;
			};
			class Item49
			{
				position[]={3561.1001,19,3626.98};
				azimut=180;
				id=246;
				side="EMPTY";
				vehicle="UO_FV432_W";
				leader=1;
				skill=0.60000002;
			};
			class Item50
			{
				position[]={3512.3206,19,3628.4656};
				azimut=180;
				id=247;
				side="EMPTY";
				vehicle="BAF_FV510_W";
				leader=1;
				skill=0.60000002;
			};
			class Item51
			{
				position[]={3503.6106,19,3628.4873};
				azimut=180;
				id=248;
				side="EMPTY";
				vehicle="BAF_FV510_W";
				leader=1;
				skill=0.60000002;
			};
			class Item52
			{
				position[]={3495.4126,19,3628.4878};
				azimut=180;
				id=249;
				side="EMPTY";
				vehicle="BAF_FV510_W";
				leader=1;
				skill=0.60000002;
			};
			class Item53
			{
				position[]={3465.8757,19,3606.7476};
				azimut=180;
				id=250;
				side="EMPTY";
				vehicle="CH_47F_BAF";
				leader=1;
				skill=0.60000002;
			};
			class Item54
			{
				position[]={3464.9189,19,3582.7114};
				azimut=180;
				id=251;
				side="EMPTY";
				vehicle="BAF_Apache_AH1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item55
			{
				position[]={3441.0137,19,3606.27};
				azimut=180;
				id=252;
				side="EMPTY";
				vehicle="BAF_Merlin_HC3_D";
				leader=1;
				skill=0.60000002;
			};
			class Item56
			{
				position[]={3439.5791,19,3582.7114};
				azimut=180;
				id=253;
				side="EMPTY";
				vehicle="AW159_Lynx_BAF";
				leader=1;
				skill=0.60000002;
			};
			class Item57
			{
				position[]={3746.8501,19,3606.833};
				azimut=180;
				id=254;
				side="EMPTY";
				vehicle="CH_47F_BAF";
				leader=1;
				skill=0.60000002;
			};
			class Item58
			{
				position[]={3745.8931,19,3582.7969};
				azimut=180;
				id=255;
				side="EMPTY";
				vehicle="BAF_Apache_AH1_D";
				leader=1;
				skill=0.60000002;
			};
			class Item59
			{
				position[]={3721.9871,19,3606.3555};
				azimut=180;
				id=256;
				side="EMPTY";
				vehicle="BAF_Merlin_HC3_D";
				leader=1;
				skill=0.60000002;
			};
			class Item60
			{
				position[]={3720.5525,19,3582.7969};
				azimut=180;
				id=257;
				side="EMPTY";
				vehicle="AW159_Lynx_BAF";
				leader=1;
				skill=0.60000002;
			};
			class Item61
			{
				position[]={3635.9187,19,3628.3879};
				azimut=180;
				id=258;
				side="EMPTY";
				vehicle="BAF_FV510_D";
				leader=1;
				skill=0.60000002;
			};
		};
		class Markers
		{
			items=35;
			class Item0
			{
				position[]={3382.9702,19,3601.7932};
				name="respawn_west";
				type="Empty";
				angle=-48.284096;
			};
			class Item1
			{
				position[]={3500.6162,19,3585.6694};
				name="3xrif";
				text="3x Rifle Sections";
				type="hd_flag";
			};
			class Item2
			{
				position[]={3532.9675,19,3585.7156};
				name="3xrif_2";
				text="3x Rifle Sections";
				type="hd_flag";
			};
			class Item3
			{
				position[]={3559.5369,19,3585.8406};
				name="3xrif_3";
				text="3x Rifle Sections";
				type="hd_flag";
			};
			class Item4
			{
				position[]={3533.2969,18.943445,3565.6548};
				name="PLTHQ_1";
				text="A Company (Copper)";
				type="hd_flag";
			};
			class Item5
			{
				position[]={3503.4673,18.995981,3579.5981};
				name="PLTHQ";
				text="A Company 1 Platoon";
				type="hd_flag";
			};
			class Item6
			{
				position[]={3497.489,19,3593.9299};
				name="3xrif_1";
				text="1'1";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item7
			{
				position[]={3505.2419,19,3594.9204};
				name="3xrif_1_1";
				text="1'2";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item8
			{
				position[]={3513.2378,19,3594.9697};
				name="3xrif_1_2";
				text="1'3";
				type="hd_flag";
				angle=-1.1194296;
			};
			class Item9
			{
				position[]={3534.9031,19,3580.2222};
				name="PLTHQ_2";
				text="A Company 2 Platoon";
				type="hd_flag";
			};
			class Item10
			{
				position[]={3530.3845,19,3594.6331};
				name="3xrif_1_3";
				text="2'1";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item11
			{
				position[]={3537.4841,19,3594.1936};
				name="3xrif_1_1_1";
				text="2'2";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item12
			{
				position[]={3545.0767,19,3594.114};
				name="3xrif_1_2_1";
				text="2'3";
				type="hd_flag";
				angle=-1.1194296;
			};
			class Item13
			{
				position[]={3562.0015,18.992249,3579.2249};
				name="PLTHQ_3";
				text="A Company 1 Platoon";
				type="hd_flag";
			};
			class Item14
			{
				position[]={3557.6721,19,3594.491};
				name="3xrif_1_4";
				text="3'1";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item15
			{
				position[]={3564.186,19,3594.3181};
				name="3xrif_1_1_2";
				text="3'2";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item16
			{
				position[]={3572.1238,19,3594.6208};
				name="3xrif_1_2_2";
				text="3'3";
				type="hd_flag";
				angle=-1.1194296;
			};
			class Item17
			{
				position[]={3621.4148,19,3585.447};
				name="3xrif_4";
				text="3x Rifle Sections";
				type="hd_flag";
			};
			class Item18
			{
				position[]={3653.7661,19,3585.4932};
				name="3xrif_2_1";
				text="3x Rifle Sections";
				type="hd_flag";
			};
			class Item19
			{
				position[]={3680.3354,19,3585.6182};
				name="3xrif_3_1";
				text="3x Rifle Sections";
				type="hd_flag";
			};
			class Item20
			{
				position[]={3654.0955,18.945671,3565.4324};
				name="PLTHQ_1_1";
				text="A Company (Copper)";
				type="hd_flag";
			};
			class Item21
			{
				position[]={3624.3108,18.984219,3578.4219};
				name="PLTHQ_4";
				text="A Company 1 Platoon";
				type="hd_flag";
			};
			class Item22
			{
				position[]={3618.2852,19,3594.2754};
				name="3xrif_1_5";
				text="1'1";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item23
			{
				position[]={3625.9873,19,3594.2522};
				name="3xrif_1_1_3";
				text="1'2";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item24
			{
				position[]={3633.9172,19,3594.9653};
				name="3xrif_1_2_3";
				text="1'3";
				type="hd_flag";
				angle=-1.1194296;
			};
			class Item25
			{
				position[]={3655.6868,19,3580.1812};
				name="PLTHQ_2_1";
				text="A Company 2 Platoon";
				type="hd_flag";
			};
			class Item26
			{
				position[]={3651.1804,19,3594.9783};
				name="3xrif_1_3_1";
				text="2'1";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item27
			{
				position[]={3658.282,19,3594.5396};
				name="3xrif_1_1_1_1";
				text="2'2";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item28
			{
				position[]={3665.8889,19,3594.823};
				name="3xrif_1_2_1_1";
				text="2'3";
				type="hd_flag";
				angle=-1.1194296;
			};
			class Item29
			{
				position[]={3682.7922,19,3579.2295};
				name="PLTHQ_3_1";
				text="A Company 1 Platoon";
				type="hd_flag";
			};
			class Item30
			{
				position[]={3678.4675,19,3594.8367};
				name="3xrif_1_4_1";
				text="3'1";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item31
			{
				position[]={3684.981,19,3594.6611};
				name="3xrif_1_1_2_1";
				text="3'2";
				type="hd_flag";
				angle=-0.26920485;
			};
			class Item32
			{
				position[]={3692.9231,19,3594.9663};
				name="3xrif_1_2_2_1";
				text="3'3";
				type="hd_flag";
				angle=-1.1194296;
			};
			class Item33
			{
				position[]={3533.4602,19,3612.9763};
				name="PLTHQ_1_2_2";
				text="Woodland";
				type="hd_flag";
			};
			class Item34
			{
				position[]={3652.8799,19,3614.5281};
				name="PLTHQ_1_2_2_1";
				text="Desert";
				type="hd_flag";
			};
		};
		class Sensors
		{
			items=1;
			class Item0
			{
				position[]={3570.5083,19,3532.1392};
				a=200;
				b=200;
				activationBy="WEST";
				interruptable=1;
				age="UNKNOWN";
				expActiv="{_x disableAI ""MOVE""; _x disableAI ""TARGET"";} foreach allunits; hint ""AI off"";";
				class Effects
				{
				};
			};
		};
	};
	class Intro
	{
		addOns[]=
		{
			"utes"
		};
		addOnsAuto[]=
		{
			"utes"
		};
		randomSeed=4869317;
		class Intel
		{
			startWeather=0.40000001;
			forecastWeather=0.25;
			year=2008;
			month=10;
			day=11;
			hour=14;
			minute=20;
		};
	};
	class OutroWin
	{
		addOns[]=
		{
			"utes"
		};
		addOnsAuto[]=
		{
			"utes"
		};
		randomSeed=10470272;
		class Intel
		{
			startWeather=0.40000001;
			forecastWeather=0.25;
			year=2008;
			month=10;
			day=11;
			hour=14;
			minute=20;
		};
	};
	class OutroLoose
	{
		addOns[]=
		{
			"utes"
		};
		addOnsAuto[]=
		{
			"utes"
		};
		randomSeed=14989315;
		class Intel
		{
			startWeather=0.40000001;
			forecastWeather=0.25;
			year=2008;
			month=10;
			day=11;
			hour=14;
			minute=20;
		};
	};
