A player (that is, a registration) should have the following faction state given the following conditions:

`0` **(Human)**: A player is human *if and only if* they have a Registration and **zero** entries in the Tags table.

`1` **(Zombie)**: A player is a zombie *if and only if* they have a non-mission entry in the `Tags` table **and** have not starved.

`2` **(Deceased)**: A player is deceased *if and only if* they have an entry in the `Tags` table **and** have starved.

Definition of "Starved": Players starve 49 hours after their most recent entry in the `Tags` field (1 hour incubation + 48 hour life) or 48 hours after their most recent entry in `Feed`.

Definition of "Non-Mission": A Tag is "non-mission" if it has a nil mission_id. Non-mission tags will be used for calculating point totals **and** player state while mission tags will only be used for calculating point totals.

How will this work with admin modification?
==
Defining rules like this leaves little flexibility for admins to change game state. The following rules should apply, should an admin needs to change a player's state:

* **Human -> Zombie**: The admin registers a "dummy kill" with the tagger_id=nil and the tagee_id=[the player's id]. Since this is a non-mission kill, the mission_id should be nil.
* **Zombie -> Human**: (in the case of a mistaken tag) - The tag entry should be deleted.
* **Zombie -> Deceased**: (in the case that a recent `Feed` entry is illegitimate) - The recent feed entry should be deleted.
* **Zombie -> Deceased**: (in any other case): ???? The time-calculation is not modifiable.
* **Deceased -> Zombie**: A dummy entry in `Feeds` should be created with tag_id=nil. If the admin chooses to not give the zombie a full 48 hours, then the feed time should be pro-rated backwards so the zombie becomes deceased at the designated time.