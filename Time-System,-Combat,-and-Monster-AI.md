## The Timing System
This game's timing system is extremely simple for roguelikes. You move, and then all the monsters move in order of how fast they are.

## Combat
In combat, if the player has a lower speed then the monster, the player goes first, otherwise the monster goes first. The player deals damage or misses, the monster deals damage or misses (results shown in the log).

## Monster AI
Monsters can see a certain distance, and if you are within that distance and not hiding behind a wall or pillar, they can see you.
Monsters have several attributes besides how far they can see: aggressiveness and ranged attacks. Ranged monsters will shoot at you instead of moving towards you. Aggressive monsters move towards you directly, instead of wandering like non-agressive monsters do.