# Architecture Guide
This is a document describing the ideal state of the Mo' Bends architecture. This is how it should all work in the end, and is the current target for the **1.0.0** release of **Mo' Bends** for **1.16.4**.

## Assets
In the new architecture, I chose to separate the assets (animations, models, state-machines) from the systems. This is done because assets shouldn't have
to change between versions of Minecraft, they shouldn't depend on which version of Minecraft the animations are being played and applied on. The systems
on the other hand work hand-in-hand with the Minecraft code in order to bring these assets to life. The code should be general, minimal and testable so that porting is easier.

These asset files can be provided by both resource-packs as well as mods, which allows for the following:
- Mods can provide their own metadata or even animations that will show up when used alongside Mo' Bends,
- Resource-pack creators can create animation-sets for whatever mob they want, even outside of the the default animation-set (as long as they provide mutation data),

A resource-pack that wants to add animations for mobs can contain the following:
- **Animator files** - this is a file in a custom binary format holding animation data and a description of a finite-state-machine that controls when certain animations will get played. They have to specify which *mutator* they're basing their animators on to avoid conflicts and increase compatibility. This coupling could in theory allow users to swap between mutators and their associated animation sets on the fly.
- **Mutator files** - .json files containing instructions on how a model should be mutated (what body parts should change and how) in order to then have a wider range of motions the character is able to perform. Default mutators for some mobs are shipped with Mo' Bends, so you can just base your animations on those.
- **Part map files** - .json files which the system is going to use to translate body part names into internal code field names. This separation is useful since the names of body parts in-code change frequently from version to version, and we want to keep these resource-packs as cross-version as we can. These files are rarely going to have to get created by resource-pack creators, unless they want to animate a mob outside of vanilla.

## Finite State Machines (KUMO)
*Finite state machines* allow us to describe how characters should react to their current state and to the state of their world. The reactions have to be purely visual, as in animations (so no additional interaction and/or functionality from mobs). These finite state machines are described in binary form, contained within *animator* files.