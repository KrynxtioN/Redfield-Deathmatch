<a name="top"></a>

<div align="center">

# 🎯 Redfield Deathmatch

**A competitive PvP gamemode for Multi Theft Auto: San Andreas**

[🎬 Watch gameplay](https://youtu.be/w5DOkOPpvhg)　·　[✨ Features](#gameplay)　·　[📸 Screenshots](#gallery)　·　[⚙️ Installation](#setup)

</div>

## 🔥 Welcome to the arena

Two players left. Your teammates are watching from spectator mode. Somewhere around the corner, the last Yakuza player is waiting for you to make the first move.

That’s a round of **Tactics**. For a change of pace, invite your friends to a private **Deagle** lobby or take an M4 into **Deathmatch**. In both Free-for-All arenas, everyone’s a target.

> 🏆 **Chasing the top spot?** Each arena tracks your progress separately. Check your stats after a few rounds and see where you play best.

---

<a name="gameplay"></a>

## ✨ Features

### ⚔️ Tactics Arena

The **Angels of Death** face the **Yakuza** in round-based team combat. Teams are assigned automatically, and maps rotate between matches. VIP players with the right rank can choose the map.

Watch the rest of the round as a spectator if you go down early. Tactics tracks individual kills, deaths, damage, and MVP honors, with rewards based on your performance.

### 🔫 Deagle Arena

**One weapon. No teammates.** Every player carries a Desert Eagle in this Free-for-All arena.

Create a lobby, pick a map, and set the player limit. Give the room a name and a welcome message, then add a password if you want to keep the match between friends. VIP ranks unlock more lobby options.

### 💥 Deathmatch Arena

Bring a **Desert Eagle, MP5, M4, or rifle** into a classic Free-for-All. Try the MP5 in tight spaces or take the rifle somewhere with a clear line of sight.

Host your own lobby, adjust the settings, and choose from multiple maps. VIP players get additional ways to customize the match.

### 🎮 Beyond the arena

<details>
<summary>👤 <strong>Accounts &amp; player progression</strong></summary>

Register once and sign in to pick up where you left off. MySQL stores your arena progress, playtime, money, GDM Coins, unlocked skins, and VIP status between sessions.

</details>

<details>
<summary>💰 <strong>Money &amp; GDM Coins</strong></summary>

Earn money for kills and damage dealt. Tactics matches, paydays, and minigames offer more ways to earn rewards. Visit the weapon shop between rounds and track your GDM Coins, the game’s premium currency, separately from your cash.

</details>

<details>
<summary>📦 <strong>Lootboxes &amp; skins</strong></summary>

Open lootboxes to unlock GTA: San Andreas character skins ranging from **Common** to **Mythic**. Every skin you unlock stays in your collection, so you can switch back to an old favorite at any time.

You can also earn free lootboxes when you meet the in-game requirements.

</details>

<details>
<summary>💎 <strong>VIP ranks</strong></summary>

**Bronze**, **Silver**, and **Gold** offer different perks. Depending on your rank, you can host larger lobbies, save your lobby settings, play additional maps, or choose the next Tactics map.

Other rank benefits include higher rewards and shop discounts.

</details>

<details>
<summary>🏆 <strong>Achievements &amp; statistics</strong></summary>

Unlock achievements as you reach milestones. Compare your kills, deaths, and damage across arenas, check your playtime and MVP count, and see where you stand on the leaderboards.

</details>

<details>
<summary>🎲 <strong>Minigames, spectating &amp; combat</strong></summary>

Keep an eye on chat for random minigames, or switch to spectator mode to watch other players. The gamemode uses custom logic to register hits and calculate damage.

</details>

<details>
<summary>🖥️ <strong>Interface &amp; languages</strong></summary>

Choose **English or German** and get started with the tutorial and help menu. A custom HUD, scoreboard, and player name tags keep match information in view. Custom chat, notifications, and info boxes carry messages during play.

</details>

<details>
<summary>🛡️ <strong>Server administration</strong></summary>

Staff can manage the server through the gamemode’s built-in administration tools.

</details>

---

<a name="setup"></a>

## ⚙️ Installation

You’ll need an MTA:SA server and a MySQL database.

### 1. Install the resource

Clone or download the repository. Place the gamemode in your server’s `resources` directory.

```text
resources/
└── RedfieldDeathmatch/
```

### 2. Configure MySQL

1. Create a MySQL database for the gamemode.
2. Import the database schema or create the required tables manually.
3. Open `RegisterLogin/sRegisterLogin.lua` and update the connection settings to match your database.

### 3. Start the gamemode

Run this command in the MTA server console.

```text
start RedfieldDeathmatch
```

### 4. Verify the installation

Check the console for startup errors and MySQL connection failures. Register a test account, play a round, and sign back in to confirm that your arena statistics persist.

---

<a name="gallery"></a>

## 📸 Screenshots

[Watch the gameplay video on YouTube](https://youtu.be/w5DOkOPpvhg)

<p align="center">
  <img src="Screenshots/1.png" width="48%" alt="Redfield Deathmatch screenshot 1">
  <img src="Screenshots/2.png" width="48%" alt="Redfield Deathmatch screenshot 2">
  <img src="Screenshots/3.png" width="48%" alt="Redfield Deathmatch screenshot 3">
  <img src="Screenshots/4.png" width="48%" alt="Redfield Deathmatch screenshot 4">
  <img src="Screenshots/5.png" width="48%" alt="Redfield Deathmatch screenshot 5">
  <img src="Screenshots/6.png" width="48%" alt="Redfield Deathmatch screenshot 6">
</p>

<details>
<summary>📷 <strong>View 15 more screenshots</strong></summary>

<p align="center">
  <img src="Screenshots/7.png" width="48%" alt="Redfield Deathmatch screenshot 7">
  <img src="Screenshots/8.png" width="48%" alt="Redfield Deathmatch screenshot 8">
  <img src="Screenshots/9.png" width="48%" alt="Redfield Deathmatch screenshot 9">
  <img src="Screenshots/10.png" width="48%" alt="Redfield Deathmatch screenshot 10">
  <img src="Screenshots/11.png" width="48%" alt="Redfield Deathmatch screenshot 11">
  <img src="Screenshots/12.png" width="48%" alt="Redfield Deathmatch screenshot 12">
  <img src="Screenshots/13.png" width="48%" alt="Redfield Deathmatch screenshot 13">
  <img src="Screenshots/14.png" width="48%" alt="Redfield Deathmatch screenshot 14">
  <img src="Screenshots/15.png" width="48%" alt="Redfield Deathmatch screenshot 15">
  <img src="Screenshots/16.png" width="48%" alt="Redfield Deathmatch screenshot 16">
  <img src="Screenshots/17.png" width="48%" alt="Redfield Deathmatch screenshot 17">
  <img src="Screenshots/18.png" width="48%" alt="Redfield Deathmatch screenshot 18">
  <img src="Screenshots/19.png" width="48%" alt="Redfield Deathmatch screenshot 19">
  <img src="Screenshots/20.png" width="48%" alt="Redfield Deathmatch screenshot 20">
  <img src="Screenshots/21.png" width="48%" alt="Redfield Deathmatch screenshot 21">
</p>

</details>

---

## 📊 Project statistics

| Metric | Count |
| --- | ---: |
| Lua files | 40 |
| Other files | 363 |
| Functions | 313 |
| Lines | 5,583 |
| Characters | 266,772 |
| Comment lines | 367 |
| Comment characters | 5,027 |

<p align="center"><b>🎯 See you in the arena.</b></p>

[↑ Back to top](#top)
