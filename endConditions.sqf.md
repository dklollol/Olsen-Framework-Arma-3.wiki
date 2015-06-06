The **end conditions** are checks to see if the mission has been completed. Stock these checks only run every **60 seconds**, to reduce server stress and to make sure the mission does not end immediately. But the **checking rate** can be changed in the sleep at the end of the file.

Example:

    sleep (60);

# Ending the mission
To end the mission **ENDMISSION(TEXT)** is used, where **TEXT** is the text displayed on the top of the **end screen**. You can see an example of the **end screen** and read more about it here: [End screen](https://github.com/dklollol/Olsen-Framework-Arma-3/wiki/End-screen).

You can use **`<br/>`** to make line breaks, like pressing enter, in the end screen text.

When calling **ENDMISSION** it must be called from the inside of an [**exitWith**](http://community.bistudio.com/wiki/exitWith) not a [**then**](http://community.bistudio.com/wiki/then).

Destruction example:

    if (!(alive UAZ)) exitWith {

        ENDMISSION("BLUFOR has destroyed the UAZ");

    };
_If the UAZ is dead, then the mission ends with "BLUFOR has destroyed the UAZ"._

# Linking conditions
The **end conditions** can have unlimited complexity, they can be linked **inline** with [**||** or **&&**](http://community.bistudio.com/wiki/Operators#Logical_Operators). In other words with [**OR** or **AND**](http://community.bistudio.com/wiki/Operators#Logical_Operators).

The **end conditions** can also be linked through a method called **nesting if statements**.

## Inline
Inline example: _EVAC A and EVAC B is not valid code._

    if (!(alive HVT) && (EVAC A || EVAC B)) exitWith {

        ENDMISSION("BLUFOR has executed the HVT and successfully evacuated");

    };
_If the HVT is dead and BLUFOR has evacuated from point A or point B, then the mission ends with "BLUFOR has executed the HVT and successfully evacuated"._

## Nesting
Nesting example: _BLUFORCASUALTY is not valid code._

    if (!(alive HVT)) then {

        if (BLUFORCASUALTY < 35) exitWith {

            ENDMISSION("BLUFOR has executed the HVT without too many casualties");

        } else {

            ENDMISSION("BLUFOR has executed the HVT and fucked up");

        };

    };
_If the HVT is dead and BLUFOR has taken **less** then 35% casualties then it ends with "BLUFOR has executed the HVT without too many casualties"._

_If the HVT is dead and BLUFOR has taken **more** then 35% casualties then it ends with "BLUFOR has executed the HVT and fucked up"._

# Destruction condition
Destroying **static objects** or **vehicles** or killing **high value targets**, this is all coded in the same fashion. Using the function [**alive**](http://community.bistudio.com/wiki/alive) it returns true if the unit is alive. But we want it to return true, if the unit is dead, for our **end condition** so we use **!** which inverts the result.

Example:

    if (!(alive UAZ)) exitWith {

        ENDMISSION("BLUFOR has destroyed the UAZ");

    };

# Casualty condition
The casualty percentage of a team can be retrieved with **CASUALITYCHECK(TEAM, VARIABLE)**. The casualty percentage can be used to end the mission or to determine how well the mission was completed.

**TEAM** is the framework name for the team.

**VARIABLE** is the variable name where the casualty percentage will be stored.

Example:

    CASUALITYCHECK("WEST", _westCasualty);

    if (_westCasualty >= 50) exitWith {

        ENDMISSION("OPFOR DECISIVE VICTORY<br/>BLUFOR has retreated due to casualties."); 

    };

# Area condition
Comming soon!
# Waypoint condition
Comming soon!

# Item condition
Comming soon!