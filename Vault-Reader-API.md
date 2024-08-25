Welcome to the CC: Vault API Guide
make sure you are familiar with the [CC API](https://tweaked.cc/) before attempting to use
## 
The mod adds 1 peripheral called the Vault Reader. It has a single inventory slot, meant for vault gear or jewels.
All functions provided by this API will read from the item inside the slot. The peripheral also works with the normal CC: Tweaked [inventory peripheral API](https://tweaked.cc/generic_peripheral/inventory.html).
The Vault Reader is intended to be used alongside that API, its recommended to use it to transfer items in and out of the correct places after reading,
using the Vault Reader API with incorrect items will cause an error so you will need to use the inventory API to make sure the correct item is in (you can get the item name by using peripheral.getItemDetail(1).displayName()) or make sure not to transfer incorrect items in the first place.

###  API:

I will be using the name reader for demonstrations like

local reader = peripheral.wrap("vaultreader_0")

Things like jewels store data in a similar fashion to gear and functions will work on them, there may not be a get size but size is stored as an implicit and can be checked likewise.

When referring to an item, I'm referring to the item inside the Vault Reader
#
int getItemLevel()

returns the level of the item inside the reader
# 
string getRarity()

returns the item rarity in full caps:

"SCRAPPY", "COMMON", "RARE", "EPIC", "OMEGA"
# 
int getRepairSlots()

returns the max repair slots of the item
# 
int getUsedRepairSlots()

returns the amount of repair slots that have been used on the item
# 
int getImplicitCount()

returns the amount of implicits the item has
# 
int getPrefixCount()

returns the amount of prefix slots the item has

note: this includes empty prefixes
# 
int getSuffixCount()

returns the amount of suffix slots the item has

note: this includes empty suffixes
### Modifier API:

Modifiers are returned by the following functions as strings in the same form as they are displayed, for example:

 "+17 Attack Damage (15+17)"

While they are returned that way, it isn't how they are meant to be used, there are functions in the API that use that string as a parameter and return data relevant to it. When a function uses string modifier as a parameter it is referring to a string like that obtained from one of the methods.
Example:
local modifier = peripheral.getPrefix(1)
print(peripheral.getModifierValue(modifier))

this will print the numerical stat of the modifier in index 1.
## getModifier functions
# 
string getImplicit(int index)

returns the implicit in _index_ 

returned in the string form mentioned above for use with other functions later

trying to get an implicit that's out of index will return string "null"

keep in mind that the index uses array conventions, meaning for getImplicitCount() = 3, indexes 0, 1 and 2 will be available, 0 being the first.

# 
string getPrefix(int index)

returns the prefix in _index_ 

returned in the string form mentioned above for use with other functions later

trying to get a prefix that's an empty slot will return string "empty"

trying to get a prefix that's out of index will return string "null"

keep in mind that the index uses array conventions, meaning for getPrefixCount() = 3, indexes 0, 1 and 2 will be available, 0 being the first.
# 
string getSuffix(int index)

returns the suffix in _index_ 

returned in the string form mentioned above for use with other functions later

trying to get a suffix that's an empty slot will return string "empty"

trying to get a prefix that's out of index will return string "null"

keep in mind that the index uses array conventions, meaning for getSuffixCount() = 3, indexes 0, 1 and 2 will be available, 0 being the first.
## Modifier data functions
all of these use string modifier and get data according to that modifier. The string intended to be given as a parameter is the string from the getModifier functions
# 
double getModifierValue(string modifier)

returns the numerical value of _modifier_

for 1.6 Attack Speed returns 1.6

for Size 15 returns 15

for 15% Undead Damage returns 15

for Poison IV Cloud returns 4

for Soulbound returns 1
# 
double getMaximumRoll(string modifier)

returns the maximum number _modifier_ can roll in the current level tier

for 1.6 Attack Speed(1.2-1.8) returns 1.8

for 15% Undead Damage(10%-45%) returns 45

for Poison IV Cloud returns 4

for Soulbound returns 1
#
double getMinimumRoll(string modifier)

returns the minumum number _modifier_ can roll in the current level tier

for 1.6 Attack Speed(1.2-1.8) returns 1.2

for 15% Undead Damage(10%-45%) returns 10

for Poison IV Cloud returns 4

for Soulbound returns 1

# 
string getName(String modifier)

returns the modifier type of _modifier_

returns it as a string with the same name as displayed in the tooltip but no spaces, in case of the number being displayed in text (Poison IV Cloud) the number wont be included in the text (PoisonCloud)

for 15% Undead Damage returns "UndeadDamage"

for Chilling IV Cloud returns "ChillingCloud"
# 
string getType(string modifier)

returns a string of what kind of modifier _modifier_ is

"empty" means its an empty modifier slot

"null" means its a null modifier slot

note: null does not mean it has been checked as a valid modifier, it just means the index of the getModifier function was too big (hence the string itself was null)

"crafted" means its a modifier that's been crafted onto the gear piece via the modifier workbench

"legendary" means its a legendary roll modifier

"regular" means its none of the above

### Jewel specific functions
int getUsedFreeCuts()

returns the amount of times the jewel has been cut

### Inscription reading functions

int getCompletion()

returns the completion percentage as an int (same as displayed in the tooltip)

5% completion returns 5
# 

double getInstability() 

returns the instability percentage as a double (same as displayed in the tooltip)

3.5% instability returns 3.5
# 
int getTime()

returns the inscription time in seconds

1:32 returns 92

# 
string getRoom()

returns the room name as a string (same as displayed in the tooltip)

if there is no room returns "Empty"

1x Crystal Caves returns "Crystal Caves"
