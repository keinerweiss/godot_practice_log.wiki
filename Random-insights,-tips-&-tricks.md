This is a collection of issues and solutions that are too short and disconnected so that a separate article makes no sense.

**The player character is not visible or the scene around disappears on game start**
> Debug the position of the player. My case: i put in an "else" to "jump()" which constantly dropped the y-postion.

**Disconnect particles from the emmitter once created so the emitter can move around without the particles following**
> Particle System: Drawing - Local Coords = off

**Make particles fade**
> ParticlesMaterial - Color - ColorRamp - Gradient. Go from white+alpha:255 to white+alpha:0