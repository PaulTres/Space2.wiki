# Fire control

AI fire control can be supplanted by a player-driven fire control otherwise it will fire on its own, with reduced aggression and accuracy. 

If the flag "TargetUnits" is not set, AI fire control will only fire on enemy units its own when a player fire control is not present in the local hierarchy. The flag should be set by default. The AI will still fire at enemy projectiles if "TargetProjectiles" is set.

AI fire control uses the center of its target as the target position, accounting for linear velocity and with a margin of error.

Player fire control uses a sphere cast to determine the target point and the same targeting selection logic as [IPC](https://github.com/PaulTres/Space).

# Pathfinding