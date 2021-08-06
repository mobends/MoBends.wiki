This document describes the problems regarding the creating of a global system for working custom armors.

### How Minecraft's armors work:
- Armors model instances are used across entities, and across body-parts.
- If we'd want some body parts to stay vanilla, and some not, we'd have to somehow show
  the same instance in different states in the same frame.
- We can't create another instance, since some armors are custom.
- *There's also the "Resource" type armors, which I need to look further into (Ice & Fire: Dragons is an example of using those).*

### Things that the outside world can do to the instances:
- Changing visibility between renders of the same part in a single frame.

### Assumptions:
- We assume that the amount of boxes stay constant (no new boxes are added past initialization).

### Goals:
- Switching between vanilla and mutated has to be completely reversible, otherwise we get wierd disapearance glitches.
- Each original part has a visibility group associated with it. That means that the visibility
  of each of the mutated parts is synced with the original.
- If a box has been mutated, we keep the original saved, so that when we need to swap, we swap.
- The original rotation point and rotation angles have to stay unaltered, and they have
  to behave as they were during vanilla, so that when we swap all the rotations and positions are consistant.
  