Custom **group names** are really important since they clear up all **confusion** about what squad people are in. 

Custom **group names** are handled by the [gear script](https://github.com/dklollol/Olsen-Framework/wiki/gear.sqf). It has to be set on every squad member, to make sure that even if only 1 guy slots into the squad, the custom **group name** will still be displayed. 

The following line is put into the **initialization field** of the unit, **please see** [gear script](https://github.com/dklollol/Olsen-Framework/wiki/gear.sqf).

Example:

    [this, "SL", "1.1 HITMAN"] call GEARSCRIPT;

![example](http://s29.postimg.org/nn240x4av/hitman.png)

![End screen example](http://i44.tinypic.com/e97k87.png)