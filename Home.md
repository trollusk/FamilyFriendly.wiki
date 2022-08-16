Welcome to the FamilyFriendly wiki!

TODO

- see if we can add cages and jailers to Camps
- DataCmd to toggle "NPC pickup" and "disappearing corpses"
  - make blueprint of DataCommand class
    - override DoCommand function, this will create event in Event Graph, this event is called when the command is entered
  - make datatable of structure Blueprint Command Data Row (merge it in ModController)
    - rowname = name of command
    - command class = the blueprint class you created
- make passive NPCs flee from combat

STEALTH

Buff: hidden
- upon crouching, if not carrying torch and not currently targeted, apply buff
- periodically check, and dispel buff if:
  - carrying light source
  - in combat
  - enemy PC is close
- dispel if
  - un-crouch
  - take damage

effects of buff
- translucent material
- npcs' detection radius is greatly reduced (esp if in grass)
  - amount depends on equip weight, armour weight, agility, darkness

attack while undetected: 3x damage and dispel buff


- Invisible while crouched in foliage, if not in combat
