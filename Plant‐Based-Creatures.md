# Plant-Based Creatures (PBCs)

**Types**: Lunaphyll, Xylora, Morbiora

- All PBCs will have a 50 Hydrex element, and this won't have any effect on the plant.
- **Resistance Elements**: Each PBC will have all 4 resistant elements with values from 0 to 100 generated randomly when they are created.
- The element that corresponds to the climate where the tree spawns at will be referred to as C for creating formulas.
- Each PBC will live for rounds as per this calculation: 400 * c/100.
- When a tree dies, it will not disappear immediately, but in each round it will lose a fruit.
- When the number of fruits gets to zero, it will string for 4 more rounds and then disappear.
- In each cycle (div by 50), chances of a new tree spawning will be: 0.5c/100.

## Reproduction of PBCs
- If a plant is reproduced without a parent plant, all values will be generated randomly; otherwise
- A plant will inherit all its features from its parent: the C element will increase by 1 while all the other elements will decrease by 1.
