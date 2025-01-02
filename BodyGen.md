# 🧠 BodyGen - Everything You Need to Know
**BodyGen** is a *part* of [LooksMenu](https://www.nexusmods.com/fallout4/mods/12631) that allows you to apply different body presets to in-game characters.

## 💪 Advantages of BodyGen
It allows you to *diversify* your game world. Every NPC will have a different body (preset), which is both realistic and *immersive*.

On top of that, you can set the specific (Unique) NPCs to have a certain body preset - you're in full control! This is mostly used on Companions, but nothing stops you from applying it to other, *unique, but not so unique*, NPCs.

## 📦 How to get it?
If you already have the mentioned [LooksMenu](https://www.nexusmods.com/fallout4/mods/12631), you already have it!

If you're only just installing the LooksMenu, make sure to install all its requirements as well - nothing will work properly if the requirements are not met!

## ⚙️ How it works?
It uses your BodySlide presets (XML files), parses the slider values into one INI file (Templates) and the name of the preset into another INI file (Morphs) and then randomly applies it to characters in-game.

## 📃 Morphs & Templates
**BodyGen** has **2** files: ***Morphs*** and ***Templates***. Both of these are *.ini* files, and both need to be generated for it to function.

### 📌 Morphs.ini:
This file is like your *master controller* of the body presets. Inside this file, you control the races and characters. **Morphs.ini** is responsible for specifying which race has which body presets available to it, and which character will have which body preset.

Simple morphs.ini file example:
<p align="center">
  <img src="https://github.com/user-attachments/assets/748f494a-4791-455c-a854-2bd452b5e524" />
</p>

As seen in the above image, both the `All|Female|HumanRace` and `All|Female|GhoulRace` represent the filters used to apply the presets to. `All|Female|HumanRace`, for example, define the presets for **ALL** characters that are of **Female** sex and members of **Human** race.

The presets themselves (`Preset1|Preset2|Preset3|Preset6|Preset7`) are your body presets (BodySlide presets) - those XMLs. They are separated with pipe ('|').

You might've noticed that I've specified two (unique) NPCs - Curie (Synth) and Piper. That's how you set the specific character to use the specific preset. For example, Piper: `Fallout4.esm|2F1E=Preset3`. You need to specify the origin of the NPC - that being *Fallout4.esm*. Then, separate it with pipe ('|') and enter the FormID of the NPC - 2F1E in case for Piper. Finally, add '=' to specify the desired body preset and then the name of the preset - in this example case, *Preset3*.

Or, in other words:

From **Fallout4.esm** plugin, take the character whose FormID is **2F1E** and make it use the body preset '**Preset3**'.

⚠️ **Important!** The target (desired) body preset needs to be present in your **templates.ini** file! 

### 📌 Templates.ini:
This file is responsible for all the body presets. It contains the required slider information.

Example line of a **templates.ini** file:
<p align="center">
  <img src="https://github.com/user-attachments/assets/4d9596c8-37d9-4b14-bde8-3db992bc8ea2" />
</p>

Each body preset is written in such format. One line = one preset.

Worth pointing out is that the preset name ('*ExampleBodyPreset*') contains the names of all the sliders (such as '*AppleCheeks*', '*BigButt*', '*Breasts*', etc.) and their values, separated with '@'.

In case you haven't noticed, the sliders are identical to those found in XMLs, only additionally divided by 100 (value of 50 in XML = 0.50 in templates.ini).

## 💠 Performance & Limitations
✔️ Doesn't affect performance.

✔️ Relatively simple once you understand it.

❌ Limited to 128 body presets.

❌ Permanent character changes - once you first *activate* BodyGen on your save, and it changes the body preset of a character, that preset is constant for that character on that save. The only way to change it is to manually edit the character's appearance and/or revert to the save where BodyGen was not active.

## 🤔 Do I need it?
You're the boss of your own load order. You decide for yourself.

I understand that this page is quite long, but this is (my) explanation that's primarily aimed towards users who want to understand it. If you don't - I don't mind, all good here!

---

<p align="center">
  Next up: 🛠 PowerMorph Requirements<br>
  <a href="Home">[X] Return to Home</a> <a href="Introduction"><<< Previous</a> <a href="Requirements">Continue >>></a>
</p>