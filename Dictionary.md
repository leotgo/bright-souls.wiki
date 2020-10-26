# Dictionary

Here you will find definitions for the terminology used throughout the source code.

# Index

* [Actor](#actor)
* [Attribute](#attribute)
* [Attribute Container](#attribute-container)
* [Character](#character)
* [Character Faction](#character-faction)
* [Character Status](#character-status)
* [Player](#player)

# Terms and Definitions

## Actor

### Definition

An actor is an abstract base type that represents any game entity which 
has Attributes and gameplay related behavior.

### Examples

* Characters;
* An interactable door;

## Attribute

### Definition

Attributes are valued characteristics of an actor which can be:
* Written/read;
* Changed in runtime through console;
* Observed;
* Serialized;

### Examples

| Name      | Type             | Description                                    |
|-----------|------------------|------------------------------------------------|
| Health    | float            | Represents current character health.           |
| MaxHealth | float            | Represents maximum character health.           |
| Stamina   | float            | Represents current character stamina.          |
| Faction   | CharacterFaction | Represents the character faction identifier.   |
| Status    | CharacterStatus  | Represents the current status for a character. |

## Attribute Container

### Definition

### Examples

## Character

### Definition

### Examples

## Character Faction

### Definition

### Examples

## Character Status

### Definition

## Player

### Definition