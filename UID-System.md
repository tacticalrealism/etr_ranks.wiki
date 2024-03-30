The UID system has been added to enhance ranks even more!
With this system it's possible to automatically assign ranks to players using their UID.

There are 3 settings for the UID System.
* Disabled
* Config
* CBA Settings

To choose the system, you have to select the one you wish to use in the CBA Settings area of ETR Enhanced Ranks.

To find all faction/country and rank id's have a look at this file:
https://github.com/tacticalrealism/etr_ranks/blob/main/addons/assets/insignias.hpp

# Disabled
This just disables the system, and normal unit attribute will be used for players.

# Config
This system uses the config/missionConfig system.
This allows you to assign ranks with config.

This can be done in either a mod or via mission description.ext.
Both ways are done the same way. (Mod config takes priority over description.ext)

```cpp
class etr_ranks_uids {
    class germany {
        or1_soldat[] = {
            "uid1",
            "uid2"
        };
        or3a_bergefreiter[] = {
            "uid3",
            "76561198107561012"
        };
    };
    class usmc {
        e2_private[] = {
            "uid4",
            "uid5"
        };
	e8_first_sergeant[] = {
            "uid6"
        };
    };
};
```
# CBA Settings
This system uses CBA settings, which means it can be easier for those that don't feel like working with configs.

This system allows you to define up to a pre-defined amount of ranks, and which uids should be given these to.
Within the CBA Settings you can set an amount of ranks you wish to set.


```sqf
etr_ranks_functions_uidSystem = 2;
etr_ranks_uidSystem_amount = "10";
etr_ranks_uidSystem_rank_1 = '["germany","or1_soldat"]';
etr_ranks_uidSystem_uids_1 = '["76561198107561012"]';
etr_ranks_uidSystem_rank_2 = '["germany","or2_gefreiter"]';
etr_ranks_uidSystem_uids_2 = '["uid1","uid2"]';
etr_ranks_uidSystem_rank_3 = '["germany","or3a_bergefreiter"]';
etr_ranks_uidSystem_uids_3 = '["uid3","uid4"]';
etr_ranks_uidSystem_rank_4 = '["germany","or3b_hauptgefreiter"]';
etr_ranks_uidSystem_uids_4 = '["uid5"]';
etr_ranks_uidSystem_rank_5 = '["germany","or4a_stabsgefreiter"]';
etr_ranks_uidSystem_uids_5 = '["uid6"]';
etr_ranks_uidSystem_rank_6 = '["germany","or4b_oberstabsgefreiter"]';
etr_ranks_uidSystem_uids_6 = '[]';
etr_ranks_uidSystem_rank_7 = '["germany","or4c_korporal"]';
etr_ranks_uidSystem_uids_7 = '[]';
etr_ranks_uidSystem_rank_8 = '["germany","or4d_stabskorporal"]';
etr_ranks_uidSystem_uids_8 = '[]';
etr_ranks_uidSystem_rank_9 = '["germany","or5a_unteroffizier"]';
etr_ranks_uidSystem_uids_9 = '[]';
etr_ranks_uidSystem_rank_10 = '["germany","or5b_stabsunteroffizier"]';
etr_ranks_uidSystem_uids_10 = '[]';
```