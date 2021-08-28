This is a guide on the commandline editor which is a built in part of Nametag Maker as of the v2.1.1 update. This system spans both `/ntm create` and `/ntm edit`.

## Creating a New Group
New groups can be created using `/ntm create`. Chances are that's why you're here. The most basic way to create a new group is to simply specify a name using the name tag. Such as `/ntm create name:helloWorld` which will create an empty group called `helloWorld`. It has no color, prefix or suffix. You can then proceed to modify the group using **Tags** and <br> `/ntm edit`.

If you'd like to get a little fancier you can specify tags in the create command. Which are described bellow in **Tags**. An example for making the nametag I use on my server would be `/ntm create name:admin permission:ntm.admin prefix:"&8[&4A&8] " color:&a weight:10`. The ordering of the tags has no effect on the resulting group.

## Modifying an Existing Group
Modifying an existing group functions very similarly to creating a new group from scratch. The difference is that you must specify the name of the group you wish to modify such as `/ntm edit admin` to modify the group named admin. This is so that for the next arguments you can select the `name:<name>` tag and rename existing groups. Say you want to rename admins to devs, `/ntm edit admin name:devs`. The edit command is fully functional with all the tags listed bellow. 

Any new data passed in by this command will **always** override the current data being stored about the group. Make sure to only add tags for what you want to modify.

## Tags
A comprehensive list of tags which can be used in `/ntm edit` and `/ntm create` follows.

| Tag   | Description |
| :----   | :---- |
| `name:<name>`   | Specifies the name of the group. Also can be used to change the name of an existing group. |
| `color:<color>`   | The ***chat*** color code for the group. A full list can be found at [Color Code List](https://minecraft.tools/en/color-code.php).|
| `permission:<node>`   | A check is made literally with Bukkit to see if a player has this permission string. If they do they get the tag. |
| `prefix:"prefix"`   | Text between the quotation marks will be set as the prefix of the group. |
| `suffix:"suffix"`   | Same as prefix just for the suffix of the group. |
| `visible:<true/false>` | Are nametags visible above the player? |
| `weight:<int>`   | The priority of the tag. Higher weights will override lower weights |

If you have spent any time around the `tags.yml` you may notice that `player:<username>` is not here. That's because it is not the best practice to use and translation to the commandline editor is a little difficult. It may be done in a future update. 