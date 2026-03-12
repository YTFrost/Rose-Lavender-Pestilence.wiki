## Idea
Every patient stores a few values that determine their state:
- **Life:** Float 0-100. Determines the life left in the patient. If reaches 0, the patient dies. Plainly visible to the player.
- **Severity:** Integer A-B. Determines how severe the patient's afflictions are.

Qualities, displayed as text:
- **Temperature:** Float -100 - 100. Affected by environment and player treatments. Displayed as: Freezing, Cold, Chilly, Normal, Warm, Hot, Cooking.
- **Moisture:** Float -100 - 100. Affected by environment and player treatments. Displayed as: Parched, Dehydrated, Thirsty, Normal, Damp, Sweating, Soaked.

Humors, invisible to the player:
- **Blood:** Float 0-100. Connected to high Temperature and high Moisture.
- **Phlegm:** Float 0-100. Connected to low Temperature and high Moisture.
- **Gall:** Float 0-100. Connected to high Temperature and low Moisture.
- **Melancholy:** Float 0-100. Connected to low Temperature and low Moisture.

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


| Range | Description | Severity |
|-------|-------------|----------|
| 0-18 | Deficiency | +2 |
| 18-22 | Mild deficiency | +1 |
| 22-28 | Normal | - |
| 28-32 | Mild excess | +1 |
| 32-100 | Excess | +2 |

## Afflictions
Depending on the patient's Severity, a number of symptoms are chosen that match the state of the humors:

| Range | Afflictions |
|-------|-------------|
| 1 | 1 |
| 2 | 2 |
| 3-4 | 3 |
| 5-6 | 4 |
| 7-8 | 5 |

| Humor | Deficiency | Mild deficiency | Mild excess | Excess |
|--|--|--|--|--|
| Blood |  | | Flushed cheeks | |
| Phlegm | | | |
| Gall | | | |
| Melancholy | | | |

## Treatment
A variety of treatments will be at the player's disposal, being unlocked as the game progresses. 