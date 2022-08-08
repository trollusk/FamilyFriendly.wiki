Welcome to the FamilyFriendly wiki!

TODO

- Only allow NPC pickup if not in combat
- Print a message when an NPC is picked up
- see if we can add cages and jailers to Camps
- in SpawnTable, what is NPCBehaviourParameters
- actor components should be added via ModController
- rename data tables/ACs to give them unique prefix
- (make thrall items heavier - seems to be impossible)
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
