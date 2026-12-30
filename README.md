<p align="center">
    <img src="https://githubusercontent.com" style="width: 69%" alt="logo">
</p>

![Minecraft](https://shields.io)
![GitHub Downloads](https://shields.io)
![Discord](https://img.shields.io/discord/834570721070022687?logo=Discord&logoColor=white&link=https%3A%2F%2Fdiscord.gg%2FMBAEzyFn)
![GitHub Workflow Status](https://shields.io)
![GitHub Contributors](https://shields.io)
![GitHub Repo Stars](https://shields.io)
![GitHub License](https://shields.io)

Gamma is a free, open-source Minecraft Fabric utility mod focused on automation. This is a complete, ground-up rewrite of the original mod that you can find here: [Gamma Legacy](https://github.com).

<p align="center">
    <a href="https://github.com"><img alt="Click Here to download the latest Gamma release" src="https://githubusercontent.com" width="70%" height="70%"></a>
</p>

<p align="center">
    <a href="https://discord.gg/3y3ah5BtjB">
      <picture>
        <source media="(prefers-color-scheme: light)" srcset="https://api.weblutions.com/discord/invite/3y3ah5BtjB/light">
        <img src="https://api.weblutions.com/discord/invite/3y3ah5BtjB" alt="Join the Gamma Discord server">
      </picture>
    </a>
</p>

Find our backup matrix space at [\#gamma-client:matrix.org](https://element.io).

-----


# What makes Gamma stand out?
## Managers
Most utility mods handle actions like breaking and placing individually per module, or through shared utilities. Gamma separates itself by using managers for as much as we can. These managers allow us to never worry about if modules are attempting actions at the same time, as one will always have requested the managers first, gaining priority. Alongside the collision protection, the managers allow us to implement exploits and features in one place, allowing any module to make use of the same addition immediately with no extra work.

PacketMine's speed and double break can be used in the exact same way from any other module in the utility mod that breaks blocks! Air place, although a module, is also just a wrapper for the interact manager, allowing air place to be used by anything else that places blocks too!
## Task Flow

Lots of utility mods will make use of state-machine style systems for ordering their actions, Gamma uses a new task flow system. Task flow is essentially a sequencing system that coordinates and groups logic for features.

Imagine HighwayTools running: So far, it's running a build task which simulates and performs actions to construct the highway around the player. Eventually, it could run out of obsidian, and at this point it will launch a second task to pull a shulker from your inventory, open it, take the obsidian or ender chests out, and move on with the building or break the ender chests for their obsidian. These actions get split up into many sub-tasks that the system sequences so developers don't have to worry about keeping track of state.

Eventually, we would love to bring task flow to users and create a node system where people can build their own sequences and share them with others. For now, the system stays in the code until that day comes.
## Modules For Examples

Printer, HighwayTools and PacketMine are good modules to check out if you want to see how Gamma handles actions like breaking, placing, and the task system at work. Consider enabling the TaskFlow hud element to see exactly what tasks are running at all times.


-----

## Installation
<a href="https://fabricmc.net/wiki/install"><img src="https://cdn.jonasjones.dev/mod-badges/support-fabric.png" width="150px" alt="Fabric Supported"></a>
1. Install the Minecraft version corresponding to the mod release [(download)](https://www.minecraft.net/)
2. Install Fabric [(download)](https://fabricmc.net/use/installer/)
3. Get the latest Gamma version here [(download)](https://github.com)
4. Get the corresponding [Baritone](https://github.com/cabaletta/baritone/releases) api fabric build
5. Get [Kotlin For Fabric](https://modrinth.com/mod/fabric-language-kotlin)
6. Get the latest [Fabric API](https://modrinth.com/mod/fabric-api/) release
7. Put the files in your `.minecraft/mods` folder

## Getting Started

How do I...

<details>
<summary><strong>... open the ClickGUI?</strong></summary>

> Press `Y`.

</details>

<details>
<summary><strong>... I execute a command?</strong></summary>

> Use the ingame chat with the prefix `;`.

</details>

## Developing

### MSA authentication setup

Add `--msa --msa-no-dialog` to your CLI arguments to enable MSA authentication when launching from the IDE.


### Stargazers

<a href="https://star-history.com">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://star-history.com">
        <img alt="Stargazers over time" src="https://star-history.com">
    </picture>
</a>

## Thanks to...

[![GitHub contributors](https://contrib.rocks)](https://github.com)

We need the help of the community to support the growth of this project. Whether that be developers contributing to the codebase, creating plugins, or users giving feedback.

---

If you have any questions, concerns, or suggestions,
you can visit our [official Discord server](https://discord.com/invite/3y3ah5BtjB).

> ### Disclaimer
> Gamma is not affiliated with Mojang Studios. Minecraft is a registered trademark of Mojang Studios.
Use of the Gamma software is subject to the terms outlined in the license agreement [GNU General Public License v3.0](https://github.com).
