To generate points at any location, call the ***PropagatePoints*** function:

![image](https://github.com/Dexied/PropagationDemo/assets/33525453/6407163e-66db-48bf-ad79-848995d16b78)

![line](https://github.com/Dexied/PropagationDemo/assets/33525453/70560b60-c235-4ee7-a74b-80ff92801b65)

This function will start generating points depending on your settings, and once the generation is complete, you will receive the result (****Points****) along with the ****OnPropagationFinished**** event

![line](https://github.com/Dexied/PropagationDemo/assets/33525453/70560b60-c235-4ee7-a74b-80ff92801b65)

* **InLocation** - Location from where the generation will start.

* **InRotation** - The direction to be used for X Y Z generation!

* **InStepDistance** - Distance between points to be generated!

* **InNumGenerations** - Total number of generations. Points are generated similar to fractals, so if you specify NumGenerations = 5 and StepDistance = 100, you will generate 5 points in all directions with a distance of 100!

* **InMaxNegativePoint** - If set to 0, the constraint is disabled and generation will go in that direction until NumGenerations runs out. If you specify a number smaller than NumGenerations, it will limit point generation! IMPORTANT: the number is specified here in the negative (e.g. -1 or -4).

* **InMaxPositivePoint** - If set to 0, the constraint is disabled and generation will go in that direction until NumGenerations runs out. If you specify a number smaller than NumGenerations, it will limit point generation! IMPORTANT: the number is specified here in the positive (e.g. 1 or 4).

* **InBlockRadius** - If 0, it is disabled. If you specify a radius, a check will take place to check for collisions before generating the point. Used to avoid generating points too close to other objects.

* **InBlockObjectTypes** - Channels to be used for collision checking.

* **InIgnoredActors** - Ignored Actors who will not participate during the collision check.