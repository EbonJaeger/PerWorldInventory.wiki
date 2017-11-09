# Commands
**/pwi help**: _Shows the help page_

**/pwi convert**: _Converts data from MultiVerse-Inventories; see below_

**/pwi reload**: _Reloads the config file and worlds file_

**/pwi setWorldDefault [default | <group_name>]**: _Sets the default inventory loadout for the specified group, or server default. If no parameter is given, it will sets the loadout for the group you are currently standing in._


### For MultiInventories Conversion
If you are converting from MV-I, simply run the "/pwi convert multiverse" command and the plugin will take care of everything. You must have MV-I running for this. Keep in mind, converting only works with MV-I version 2.5, it will not work on 2.4. When MV-I is updated from 2.4 to 2.5, it switches from yml to json files, but does not convert the data until it is used. Be sure to keep your MV-I data around, just in case something does go wrong.

A converter from MultiInv is still in the works. There is a beginning framework as of version 1.4.0; do not use it! It is not fully operational yet, and will result in errors.