Points earned by staying human:

Every hour has a "difficulty" associated with it. This difficulty is given by `1 - h/H` where `h` is *humans alive during that hour* and `H` is *total humans in the first hour*. For each player, the "difficulty" is summed for every hour the human survived -- excluding their final hour (this is to provide leniency in case of inaccurate kill reporting). Then, the difficulty value is multiplied by a constant (I'm a fan of 60, myself).
This, ideally, leads to a dynamic scoring system.