## Idea
Every patient stores a few values that determine their state:
- **Life:** Integer 0-100. Determines the life left in the patient. If reaches 0, the patient dies. Plainly visible to the player.

Qualities, displayed as text:
- **Temperature:** Integer -100 - 100. Affected by environment and player treatments. Displayed as: Freezing, Cold, Chilly, Normal, Warm, Hot, Cooking.
- **Moisture:** Integer -100 - 100. Affected by environment and player treatments. Displayed as: Parched, Dehydrated, Thirsty, Normal, Damp, Sweating, Soaked.

Humors, invisible to the player:
- **Blood:** Integer 0-100. Connected to high Temperature and high Moisture.
- **Phlegm:** Integer 0-100. Connected to low Temperature and high Moisture.
- **Gall:** Integer 0-100. Connected to high Temperature and low Moisture.
- **Melancholy:** Integer 0-100. Connected to low Temperature and low Moisture.

Values are updated every 10 seconds.
1. First, Qualities are modified by various effects. The changes will most likely be in the ballpark of +4 or -2.
2. Second, Humors are affected by the Qualities. For example, Humors related to high Temperature get changed by (Temperature/100) * maxSwing.
3. Lastly, Qualities are affected by the patient's body fighting back. This is represented by multiplying all Qualities by 98%

## Diagnosis
The first thing a player should do when presented with a patient is diagnosis. The diagnostic process differs from the modern one though, because instead of identifying the illness, what's gauged instead is the balance of Humors, as well as their state. Any humor, at any time can be:
1. In excess
2. Deficient
3. Corrupted

Each option of each humor will manifest differently and must be identified and treated by the player. An imbalance of one humor can be fixed easily by adjusting only it, but if that proves impossible through some means, will necessitate managing the remaining three Humors at larger cost. An imbalance of two Humors is the worse condition, because it requires treating multiple Humors.

The level of a humor falls into one of five categories, depending on its level in the patient's body:

| Range | Description |
|-------|-------------|
| 0-18 | Deficiency |
| 18-22 | Mild deficiency |
| 22-28 | Normal |
| 28-32 | Mild excess |
| 32-100 | Excess |

## Symptoms
| Humor | Overabundance |
|-------|---------------|
| Blood | Red/Flushed skin, warm skin, heavy heartbeat, nosebleeds, head pressure, restlessness |
| Phlegm | Pale skin, excess mucus, lethargy, slow/weak pulse, dull headaches, poor digestion, apathy, sluggishness, excessive sleeping |
| Gall | Yellowish skin/eyes, dry mouth, intense thirst, burning/itching, vomiting, sudden fevers, insomnia, aggression |
| Melancholy | Cold extremities, constipation, loss of appetite, weight loss, dry skin, irregular pulse, sadness, fear, obsession, withdrawal, religious/death fixation |
## Treatment
A variety of treatments will be at the player's disposal, being unlocked as the game progresses. 