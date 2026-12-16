<div align="center">

# 🐦 Flappy Bird

### A Flappy Bird clone built with Unity 6 & C#, playable right in your browser
<div align="center">
  <img src="<img width="1800" height="600" alt="image" src="https://github.com/user-attachments/assets/c3f2d6c6-a972-4403-9484-2034452b78ba" />
" width="600">
</div>
<br>

[![Play Live](https://img.shields.io/badge/▶_PLAY_LIVE-Click_Here-brightgreen?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ayush-joshii.github.io/Flappybird-game/)

<br>

![Unity](https://img.shields.io/badge/Unity_6-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 🎮 Play the Game

👉 **[https://ayush-joshii.github.io/Flappybird-game/](https://ayush-joshii.github.io/Flappybird-game/)**

> Works on desktop browsers. The first load may take a few seconds while the game files download.

<!-- Add a screenshot of your game as screenshot.png in this repo, then it will show here -->
<div align="center">
  <img src="screenshot.png" alt="Flappy Bird Gameplay" width="600">
</div>

---

## ✨ Features

- 🐤 **Custom bird physics**: gravity and jump logic written in C# by controlling the transform
- 🚧 **Random pipe spawner**: pipes appear at random heights with endless gameplay
- 🌄 **Parallax scrolling**: layered background and ground for depth
- 🏆 **Live score system**: score increases every time you pass a pipe
- 💥 **Collision detection**: game ends when you hit a pipe or the ground
- 🔁 **Complete game loop**: Start → Play → Game Over → Restart
- 🖥️ **Clean UI**: score, Game Over screen and Play button built with Unity uGUI
- 🌐 **Runs in the browser**: built for WebGL and hosted on GitHub Pages

---

## 🕹️ Controls

| Action | Input |
|--------|-------|
| Flap / Jump | `Space` or `Mouse Click` / `Tap` |
| Start / Restart | Click the **Play** button |

---

## 🛠️ Tech Stack

| Technology | Used For |
|------------|----------|
| ![Unity](https://img.shields.io/badge/-Unity_6-000000?logo=unity&logoColor=white) | Game engine |
| ![C#](https://img.shields.io/badge/-C%23-512BD4?logo=csharp&logoColor=white) | Game scripting |
| ![Unity UI](https://img.shields.io/badge/-Unity_uGUI-000000?logo=unity&logoColor=white) | Score, buttons and Game Over screen |
| ![WebGL](https://img.shields.io/badge/-WebGL-990000?logo=webgl&logoColor=white) | Browser build |
| ![GitHub Pages](https://img.shields.io/badge/-GitHub_Pages-222222?logo=githubpages&logoColor=white) | Live hosting |
| ![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white) | Version control |

---

## 📂 Project Structure

```
FlappyBird/
├── Assets/
│   ├── Scripts/
│   │   ├── GameManager.cs   # Game state, score, play and restart
│   │   ├── Player.cs        # Bird gravity, jump and collisions
│   │   ├── Spawner.cs       # Spawns pipes at random heights
│   │   ├── Pipes.cs         # Moves and destroys pipes
│   │   └── Parallax.cs      # Scrolling background and ground
│   ├── Sprits/              # Game sprites
│   ├── Fonts/               # Pixel font
│   ├── Prefab/              # Pipe prefab
│   └── Scenes/              # Game scene
└── ...
```

---

## 🚀 Run Locally

1. Clone the repository
   ```bash
   git clone https://github.com/ayush-joshii/Flappybird-game.git
   ```
2. Open **Unity Hub** → **Add project** → select the cloned folder
3. Open it with **Unity 6 (6000.4.7f1)**
4. Open the game scene and press ▶️ **Play**

---

## 👨‍💻 Author

**Ayush Joshi**
B.Tech CSE, Graphic Era University, Dehradun

[![GitHub](https://img.shields.io/badge/GitHub-ayush--joshii-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ayush-joshii)

---

<div align="center">

⭐ **If you liked the game, give this repo a star!** ⭐

</div>
