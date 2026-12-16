# ☢️ Minecraft Nuclear and Gun Mod 🔫

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-green?style=for-the-badge)
![Loader](https://img.shields.io/badge/Loader-Forge-orange?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-17-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> Adds guns, uranium, nuclear reactors and atomic bombs to Minecraft. Build your arsenal, run your power plant... and try to avoid a core meltdown.

---

## 📋 Table of Contents

- [Features](#-features)
- [Requirements](#-requirements)
- [Installing the .jar (tutorial)](#-installing-the-jar-tutorial)
- [Building from source](#️-building-from-source)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

### ☢️ Nuclear
- **Uranium ore** generated in the world, to be refined into fuel
- **Nuclear reactor** multiblock that produces energy
- **Radiation system**: contaminated zones, effects on the player, anti-radiation suit
- **Atomic bomb** with a massive explosion and radioactive fallout

### 🔫 Weapons
- Pistols, assault rifles, shotguns and snipers
- **Ammunition** to craft
- Reloading, recoil and aiming
- Weapon bench to craft and upgrade guns

> ⚠️ The atomic bomb can destroy a large part of your world. **Back up your save before testing it!**

---

## 📦 Requirements

| Item | Version |
|---|---|
| Minecraft Java Edition | `1.20.1` |
| Mod loader | [Forge](https://files.minecraftforge.net/) `47.x` |
| Java | `17` or newer |

> The mod does **not** work on Minecraft Bedrock (Windows 10/11, console, mobile), only on **Java Edition**.

---

## 🚀 Installing the .jar (tutorial)

### Step 1: Install Forge
1. Go to [files.minecraftforge.net](https://files.minecraftforge.net/) and pick version **1.20.1**.
2. Download the **Installer**.
3. Run the downloaded file, check **Install client**, then click **OK**.
4. Open the Minecraft launcher, select the **Forge** profile and launch the game once to create the folders, then close it.

### Step 2: Download the mod
1. Go to the [**Releases**](../../releases) tab of this repository.
2. Download the `nuclear-and-gun-mod-X.X.X.jar` file from the latest version.

> ❗ Download the **.jar** under *Assets*, not the "Source code (zip)".

### Step 3: Put the .jar in the `mods` folder
Open Minecraft's `mods` folder:

| System | Path |
|---|---|
| **Windows** | `%appdata%\.minecraft\mods` |
| **macOS** | `~/Library/Application Support/minecraft/mods` |
| **Linux** | `~/.minecraft/mods` |

💡 **Windows tip**: press `Win + R`, paste `%appdata%\.minecraft`, press Enter. If the `mods` folder doesn't exist, create it.

Then drag the `.jar` file into this folder.

### Step 4: Launch the game
1. Open the Minecraft launcher.
2. Select the **Forge 1.20.1** profile.
3. Click **Play**.
4. On the main menu, click **Mods**: *Nuclear and Gun Mod* should appear in the list. ✅

### 🖥️ Server installation
Put the same `.jar` in the `mods` folder of your Forge server, then restart it. Every player also needs the mod installed on their client.

---

## 🛠️ Building from source

```bash
git clone https://github.com/envy-wrath/-Minecraft-mod-adding-guns-uranium-nuclear-reactors-and-atomic-bombs.-Forge-1.20.1.git
cd -Minecraft-mod-adding-guns-uranium-nuclear-reactors-and-atomic-bombs.-Forge-1.20.1

# Windows
gradlew build

# macOS / Linux
./gradlew build
```

The compiled `.jar` ends up in `build/libs/`.

To run the game in development mode:
```bash
./gradlew runClient
```

---

## ❓ Troubleshooting

| Problem | Solution |
|---|---|
| The game crashes on launch | Make sure the Forge version and the Minecraft version match the ones required by the mod. |
| The mod doesn't show up | The `.jar` must be directly inside `mods`, not in a subfolder or inside a `.zip`. |
| `Unsupported class file version` | Your Java version is too old: install Java 17. |
| Lag during explosions | Lower your render distance, or allocate more RAM in the launcher (Installation settings → JVM arguments → `-Xmx4G`). |
| Conflict with another mod | Remove mods one by one to find the culprit, then open an [issue](../../issues). |
| antivirus showing up | just turn it off |
---

## 🤝 Contributing

Contributions are welcome!
1. Fork the project
2. Create a branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m "Add ..."`)
4. Push (`git push origin feature/my-feature`)
5. Open a **Pull Request**

For a bug or an idea, open an [issue](../../issues).

---

## 📜 License

This project is under the **MIT** license: see the [LICENSE](LICENSE) file.

*This mod is not affiliated with Mojang Studios or Microsoft.*
