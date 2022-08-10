Welcome to the FamilyFriendly wiki!

TODO

- remove "wheel of pain" journey step
- remove human flesh etc from loot tables
- see if we can add cages and jailers to Camps
- DataCmd to toggle "NPC pickup" and "disappearing corpses"
  - make blueprint of DataCommand class
    - override DoCommand function, this will create event in Event Graph, this event is called when the command is entered
  - make datatable of structure Blueprint Command Data Row (merge it in ModController)
    - rowname = name of command
    - command class = the blueprint class you created
- make passive NPCs flee from combat

Other mod ideas
- Invisible while crouched in foliage, if not in combat
  - translucent model
  - prevent NPCs from targeting
  - dispelled if NPC or other player gets too close, or player takes damage. Can player fire bow from a crouch?
