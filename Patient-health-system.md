## Idea
Every patient stores a few values that determine their state:
- **Life:** Float 0-100. Determines the life left in the patient. If reaches 0, the patient dies. Plainly visible to the player.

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

The level of a humor falls into one of five categories, depending on its level in the patient's body:

| Range | Description | Afflictions |
|-------|-------------|----------|
| 0-18 | Deficiency | 1 |
| 18-22 | Mild deficiency | 0 |
| 22-28 | Normal | 0 |
| 28-32 | Mild excess | 1 |
| 32-100 | Excess | 2 |

## Afflictions

| Humor | Deficiency | Excess |
|--|--|--|
| Blood | Pale Skin, Fatigue, Weak Pulse, Fainting, Cold Skin, Shortness of Breath | Flushed Cheeks, Nosebleeds, Head pressure, Restlessness, Heavy Heartbeat, Dizziness |
| Phlegm | Dry Cough, Dry Throat, Irritated Lungs, Difficulty Swallowing, Cracked Lips | Sleepiness, Poor Digestion, Sluggishness, Poor Digestion, Confusion |
| Gall | Low Motivation, Coldness, Mental Dullness, Resignation, Indecisiveness | Dry Mouth, Intense Thirst, Irritability, Insomnia, Anger |
| Melancholy | Recklessness, Impulsiveness, Excessive Laughter, Mania | Brooding, Reduced Apetite, Sadness, Paranoia, Religious Obsession, Fear of Death |

## Treatment
A variety of treatments will be at the player's disposal, being unlocked as the game progresses. 