[![Switchyard · Play now](media/banner.jpg)](https://afterhours.sameer.build/switchyard.html)

**[Play Switchyard](https://afterhours.sameer.build/switchyard.html)** · [Try the double return](https://afterhours.sameer.build/switchyard.html?mode=classic&build=63,63,86) · [Afterhours Arcade](https://github.com/SAnber15/afterhours-arcade) · [Engineering](#engineering)

# One shot. Two parries. Three trips across the gap.

Two couriers face off on a mountain railway. Hold the high ground, kick off a wall or bounce a shot under the bridge. If your rival gets the timing right, the most dangerous thing on screen is the round you just fired.

**For the best experience, play on PC with an Xbox controller.**

## Trailer

https://github.com/user-attachments/assets/79c017cf-d1d0-420e-adb5-c2cfbc6f3505

[Download the trailer · 25s · 1080p60 MP4](https://github.com/SAnber15/afterhours-switchyard/releases/download/showcase/switchyard-trailer.mp4)

<details>
<summary>Watch the social cut · 12.67s · landscape</summary>

https://github.com/user-attachments/assets/b3452478-d2a2-408f-9ce7-cd3f4be46904

[Download the social cut · 1080p60 MP4](https://github.com/SAnber15/afterhours-switchyard/releases/download/showcase/switchyard-social.mp4)

</details>

## Steal the shot

<p align="center"><img src="media/loop-2.gif" width="560" alt="One shot changes hands twice and returns to knock out Player 2."></p>

[Load the double return](https://afterhours.sameer.build/switchyard.html?mode=classic&build=63,63,86) and choose **Local duel**. Keep the right sticks neutral and the mouse still. Player 1 fires with **RT**. Player 2 blocks with **LT**. Player 1 blocks with **LT**. Leave about six tenths of a second between taps.

## Give the losing player a choice

Start with a CPU opponent in **Practice**, plug in two controllers for **Local duel** or invite a friend to a **Private online** room. Standard starts with a race to seven points, best of three matches.

In **Classic**, each player opens with a choice of five cards. Two points take a round. The loser drafts another upgrade, both players keep their builds and the first to five rounds wins. A rival who just lost four rounds can be carrying five cards to your one.

<p align="center"><img src="media/loop-1.gif" width="560" alt="A volley punches through the cargo stacks at Tideworks and bounces back."></p>

### Make cover work for you

**Burst + Barrage** turns one trigger pull into three volleys of five pellets in Classic. Add **Drill Ammo** to cut through the stacks at Tideworks. You can still stand on the platform you just fired through.

<p align="center"><img src="media/loop-3.gif" width="560" alt="A spinning saw, a bank shot and an eruption of ice on Furnace Row."></p>

### Take the fight across the gap

**Frost Slam** slows nearby enemies when you block. Pair it with **Empower** and your next shot can trigger the same effect where it lands. Drop a spinning **Saw** into the mix and even a defensive build can clear a platform. In Practice, press **Y** to combine any of 67 upgrades in the lab.

## At the controls

| Action | Xbox pad | Keys / mouse |
| --- | --- | --- |
| Move / crouch | Left stick or D-pad | A or D / S |
| Aim | Right stick | Mouse |
| Jump / wall kick | A or either bumper | W or Space |
| Fire | RT or X | Left click or F |
| Block / parry | LT or B | Right click or G |
| Reload | Click right stick | R |
| Lab / builds | Y | E |
| Pick an upgrade | D-pad and A | Click or keys 1–5 |

One controller and a keyboard also work for a local duel. The controller takes Player 2. Touch controls are available in landscape. You can remap buttons, tune the sticks and enable visual sound cues in **Controls & accessibility**.

## From the draft to the duel

<p align="center">
  <a href="media/01.jpg"><img src="media/01.jpg" width="49%" alt="Player 1 raises a shield as a Burst and Barrage volley crosses Sunset Pass."></a>
  <a href="media/02.jpg"><img src="media/02.jpg" width="49%" alt="Drill Ammo punches a route through the cargo stacks at Tideworks."></a>
</p>

<p align="center">
  <a href="media/03.jpg"><img src="media/03.jpg" width="49%" alt="Frost Slam erupts between spinning saws above the molten floor of Furnace Row."></a>
  <a href="media/04.jpg"><img src="media/04.jpg" width="49%" alt="Empower carries an icy blast and Silence across the gap."></a>
</p>

<p align="center">
  <a href="media/05.jpg"><img src="media/05.jpg" width="49%" alt="A well-timed block teleports Player 1 to the edge of the bridge."></a>
  <a href="media/06.jpg"><img src="media/06.jpg" width="49%" alt="The opening hand in Classic. Chase trades on closing speed, while Big Bullet makes a shot harder to dodge."></a>
</p>

## Engineering

![A double return on Sunset Pass](media/diagram.png)

**Keep the aim with the tap.** On a high-refresh monitor, a trigger can go down and come back up between physics updates. The game remembers the tap and where the player was aiming. A quick flick still sends a shot where the player intended, even if the stick has already sprung back.

**Keep the outcome consistent.** Practice, couch play and private rooms share a simulation that advances 120 times per second. The canvas draws up to 60 frames per second. In a private room, each browser predicts movement between updates and the server decides hits, picks and scores.

**Make a hit readable.** A fast shot can cross the arena and be reflected between two network updates. The renderer traces the incoming and outgoing paths. The bright edge of the shield counts down the guard window, and a gold flash shows the new direction. The sound mix briefly lowers the train so the return cuts through.

**Built with** TypeScript, Canvas 2D, Web Audio, the Gamepad API, Node.js, WebSockets and Vite.

## More from Afterhours

[Afterhours Arcade](https://github.com/SAnber15/afterhours-arcade) &nbsp; · &nbsp; [F1 Realistic](https://github.com/SAnber15/afterhours-f1-realistic) &nbsp; · &nbsp; [Splitshift](https://github.com/SAnber15/afterhours-splitshift) &nbsp; · &nbsp; [REDSHIFT](https://github.com/SAnber15/afterhours-redshift)

---

**[Sameer Anber](https://github.com/SAnber15) · Afterhours Racing** &nbsp; / &nbsp; [Play Switchyard](https://afterhours.sameer.build/switchyard.html)

<details>
<summary>Production credits and rights</summary>

Filmed in local duels with scripted controller inputs and custom starting builds. The game’s sound effects use edits of [CC0](https://creativecommons.org/publicdomain/zero/1.0/) field recordings from [Freesound](https://freesound.org/).

Original trailer music generated with OpenAI Sound and edited with the games’ sound effects. Display typography includes Unbounded, Barlow Condensed, Archivo Black, Space Grotesk, Space Mono and Sora.

© Sameer Anber · Afterhours Racing. All rights reserved for original showcase material. Third-party marks and works belong to their respective owners.

</details>
