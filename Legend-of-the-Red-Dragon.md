# Overview
Legend of the Red Dragon is a game popular on computer bulletin board systems (BBS) that were popular prior to the internet. Originally written by Seth Able, Legend of the Red Dragon (LotRD) is a fantasy role playing game where the player chooses a basic character archetype and proceeds to gain up to fifteen levels before attempting to challenge the antagonist Red Dragon. There are a variety of standard RPG elements (better equipment, frequenting the local ale hall, etc.) in the base game, but many BBSes had the option to install expansions with additional features. This design is based on the original game but is being done as a re-imagining for implementation as a demonstration of technical skill in various languages as both stand-alone applications and web sites.

## Data Design

### Sex
* ID: A unique identification number
* Name: The sex name
* Description: The sex description

### Class
* ID: A unique identification number
* Name: The class name
* Description: The class description

### Weapon
* ID: A unique identification number
* Name: The weapon name
* Description: The weapon description
* Cost: The cost of the weapon in coins

### Armor
* ID: A unique identification number
* Name: The armor name
* Description: The armor description
* Cost: The cost of the armor in coins

### Character
* ID: A unique identification number
* Name: A 200 ASCII character string
* Sex ID: The sex ID
* Class ID: The class ID
* Weapon ID: The weapon ID
* Armor ID: The armor ID
* Coins: The number of coins the character possesses

## Interface Design

### Character Creation

The character creation screen defines the basic characteristics. The screen first requires the player to enter a character name. The character name can be up to two hundred characters and each character can be any printable ASCII character. After the player has entered a character name, the game asks the player to choose the sex of the character. Finally, the game asks the player to choose the class for the character.