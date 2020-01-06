For convention each area model has a name pattern:
` tv_ground_t0_b0_e0`
* tv - Stands for toad-village based levels.
* ground - the model type, could be bridge.
* t[n] - Type of model, if you have two ground types then use t1,t2,t3 and so on.
* b[n]c[n] - Stands for begin and end of area model

### Official table
| TypeID | Stands-for |
|--------|:-----------------------------------:|
| 0 | normal |
| 1 | with elements such water |
| 2 | contains killzone |
| 3 | x-axis different from level pattern |


### About b[n]c[n] 

Think each area model as a puzzle piece, so to fit then correctly you need the right pieces, e.g
`
 a - tv_ground_t0_b0_e1
 b - tv_ground_t1_b1_e0
 c - tv_ground_t2_b3_e0
 d - tv_ground_t3_b0_e2

'a' area models can have 'b' area models after them, but not 'c' and 'd'
`

