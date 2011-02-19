A player (that is, a registration) should have the following faction state given the following conditions:

`0` **(Human)**: A player is human *if and only if* they have a Registration and **zero** entries in the Tags table.

`1` **(Zombie)**: A player is a zombie *if and only if* they have a non-mission entry in the `Tags` table **and** have not starved.

`2` **(Deceased)**: A player is deceased *if and only if* they have an entry in the `Tags` table **and** have starved.

Definition of "Starved": Players starve 49 hours after their most recent entry in the `Tags` field (1 hour incubation + 48 hour life) or 48 hours after their most recent entry in `Feed`.

Definition of "Non-Mission": A Tag is "non-mission" if it has a nil mission_id. Non-mission tags will be used for calculating point totals **and** player state while mission tags will only be used for calculating point totals.