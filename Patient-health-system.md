<!-- obsidian --><h2 data-heading="Idea">Idea</h2>
<p>Every patient stores a few values that determine their state:</p>
<ul>
<li><strong>Life:</strong> Float 0-100. Determines the life left in the patient. If reaches 0, the patient dies. Plainly visible to the player.</li>
</ul>
<p>Qualities, displayed as text:</p>
<ul>
<li><strong>Temperature:</strong> Float -100 - 100. Affected by environment and player treatments. Displayed as: Freezing, Cold, Chilly, Normal, Warm, Hot, Cooking.</li>
<li><strong>Moisture:</strong> Float -100 - 100. Affected by environment and player treatments. Displayed as: Parched, Dehydrated, Thirsty, Normal, Damp, Sweating, Soaked.</li>
</ul>
<p>Humors, invisible to the player:</p>
<ul>
<li><strong>Blood:</strong> Float 0-100. Connected to high Temperature and high Moisture.</li>
<li><strong>Phlegm:</strong> Float 0-100. Connected to low Temperature and high Moisture.</li>
<li><strong>Gall:</strong> Float 0-100. Connected to high Temperature and low Moisture.</li>
<li><strong>Melancholy:</strong> Float 0-100. Connected to low Temperature and low Moisture.</li>
</ul>
<p>Patient's update every 30 seconds.</p>
<ol>
<li>Effects from existing Afflictions take effect.</li>
<li>Humors  are updated based on the Patient's Temperature and Moisture.</li>
<li>Afflictions are updated based on Humors.</li>
<li>Temperature and Moisture are dampened by a constant modifier.</li>
</ol>
<h2 data-heading="Diagnosis">Diagnosis</h2>
<p>The first thing a player should do when presented with a patient is diagnosis. The diagnostic process differs from the modern one though, because instead of identifying the illness, what's gauged instead is the balance of Humors, as well as their state. Any humor, at any time can be:</p>
<ol>
<li>In excess</li>
<li>Deficient</li>
<li>Corrupted</li>
</ol>
<p>The level of a humor falls into one of five categories, depending on its level in the patient's body:</p>

Range | Description | Afflictions
-- | -- | --
0-18 | Deficiency | 1
18-22 | Mild deficiency | 0
22-28 | Normal | 0
28-32 | Mild excess | 1
32-100 | Excess | 2


<h2 data-heading="Treatment">Treatment</h2>
<p>A variety of treatments will be at the player's disposal, being unlocked as the game progresses. </p>