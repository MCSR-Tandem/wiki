# Setup
> [!IMPORTANT]
> MCSR Tandem is currently in closed beta, so the only way to get whitelisted is the official [Discord](https://mcsrtandem.com/discord). However, you can also update the mod using [Modrinth](https://modrinth.com/mod/mcsr-tandem). *Do not trust download links from other websites or servers.*

## Getting Whitelisted
1. Join the [Discord server](https://mcsrtandem.com/discord).[^2]
2. Fill out the form in [#mod-playtest-info](https://discord.com/channels/1567936318644953279/1573171228183765003). 
    - If you do it correctly, you'll gain access to tester channels within 1-5 minutes.
3. Once you have access, read [#tester-info-IMPORTANT](https://discord.com/channels/1567936318644953279/1572084297152864296). 
    - It will guide you through whitelisting your Minecraft account, as well as provide a link to the mod download.

If you have any issues with the whitelist, please see the [FAQ](/Install/FAQ).

[^2]: Required, as the whitelist system links to your Discord.

## Installing Prism Launcher
> [!NOTE]
> You can use any of the allowed launchers for SRC leaderboards[^3], but we'll be focusing on [Prism Launcher](https://prismlauncher.org) because of its popularity, as well as its quality-of-life features for setup and troubleshooting.

To install Prism Launcher, you'll first want to visit https://prismlauncher.org/download

It should automatically detect your operating system, under which you'll have a few options.

### Windows
Windows users will have a choice between x86-64 and ARM64, two different CPU architectures. As a rule of thumb, **the vast majority should use x86-64**, specifically if you're running an AMD (such as Ryzen) or Intel CPU. **However,** if you have a Snapdragon or NVIDIA CPU (not graphics card), you should pick ARM64. *If you're unsure, check in Task Manager, under the Performance tab.*

![Screenshot of a CPU name in Task Manager](img/guide_cpucheck.png)

From there, it is your choice between Installer (.exe) and Portable (.zip). For simplicity, it's usually **best to use the Installer**, but if you think Portable may be better for your use case, feel free to try it.

### Steam Deck / Linux

If you're on Steam Deck, follow the instructions on Prism's download page.

If you're on another Linux system, you can scroll down or use Ctrl+F on the download page to see instructions for your distro's package manager, or use the AppImage and Portable installs. **Flathub is not recommended** because it's [incompatible with Waywall](https://tesselslate.github.io/waywall/00_setup.html#:~:text=If%20your%20Minecraft%20launcher%20of%20choice%20is%20installed%20in%20some%20sort%20of%20container%20(e.g.%20Flatpak)%2C%20then%20waywall%20will%20not%20work.), a useful tool for speedrunning on Linux.

### macOS

Follow the instructions on Prism's download page.

[^3]: See Section A.1.1 of the [Java Edition Speedrunning Rules ](https://mc.sr/rules).

## Installing the Mod
> [!TIP]
> If you already have an MCSR Ranked instance on your launcher, you can make a copy of it and replace the Ranked mod with MCSR Tandem.[^4] *If you see an "Incompatible mods found!" error, please see the [FAQ](/Install/FAQ#im-getting-an-incompatible-mods-found-error).*

> [!TIP]
> If you just want the Tandem mod on its own, you can get the most recent version of the .jar from [Modrinth](https://modrinth.com/mod/mcsr-tandem).

Once you have Prism Launcher, you can visit the following links[^5] and click "Download modpack":
- [Windows/Linux](https://mc.sr/mods/?version=1.16.1&category=random_seed&mod=antigone&mod=antiresourcereload&mod=atum&mod=fast_reset&mod=forceport&mod=hermes&mod=krypton&mod=lazydfu&mod=lazystronghold&mod=lithium&mod=sleepbackground&mod=sodium&mod=speedrunapi&mod=speedrunigt&mod=starlight&mod=state-output&mod=voyager&mod=worldpreview&mod=mcsrtandem)
- [macOS](https://mc.sr/mods/?version=1.16.1&category=random_seed&macos=&mod=antigone&mod=antiresourcereload&mod=atum&mod=boundlesswindow&mod=fast_reset&mod=forceport&mod=hermes&mod=krypton&mod=lazydfu&mod=lazystronghold&mod=lithium&mod=sleepbackground&mod=sodiummac&mod=speedrunapi&mod=speedrunigt&mod=starlight&mod=state-output&mod=voyager&mod=worldpreview&mod=mcsrtandem)

If you know how to use the StandardSettings mod:
- [Windows/Linux (w/ StandardSettings)](https://mc.sr/mods/?version=1.16.1&category=random_seed&mod=antigone&mod=antiresourcereload&mod=atum&mod=fast_reset&mod=forceport&mod=hermes&mod=krypton&mod=lazydfu&mod=lazystronghold&mod=lithium&mod=sleepbackground&mod=sodium&mod=speedrunapi&mod=speedrunigt&mod=standardsettings&mod=starlight&mod=state-output&mod=voyager&mod=worldpreview&mod=mcsrtandem)
- [macOS (w/ StandardSettings)](https://mc.sr/mods/?version=1.16.1&category=random_seed&macos=&mod=antigone&mod=antiresourcereload&mod=atum&mod=boundlesswindow&mod=fast_reset&mod=forceport&mod=hermes&mod=krypton&mod=lazydfu&mod=lazystronghold&mod=lithium&mod=sleepbackground&mod=sodiummac&mod=speedrunapi&mod=speedrunigt&mod=standardsettings&mod=starlight&mod=state-output&mod=voyager&mod=worldpreview&mod=mcsrtandem)

You can then drag-and-drop the downloaded .mrpack file into Prism and click OK to make a Tandem instance. The only configuration needed before launching is to update your Java to 17+ because it defaults to 8. See the [FAQ](/Install/FAQ#if-it-mentions-java-hotspot-tm-or-java-8-update-your-instances-java-to-17) if you don't know how.

> [!NOTE]
> For further general speedrunning setup (such as Ninjabrain Bot, StandardSettings, Toolscreen), we'll point you to Chapter 1 of [Couriway's Metafy Guide](https://metafy.gg/guides/view/ultimate-minecraft-speedrun-guide-cIzfjeTmwOm/chapter-1-setup-and-introduction-to-minecr-27gkaYtpx61), a community project to make information about Minecraft speedrunning more accessible. The rest of this wiki will pertain to MCSR Tandem in specific.

[^4]: For MCSR Launcher, you may have to change the instance to a Fabric one, or disable the Ranked mod instead of uninstalling.

[^5]: [mc.sr](https://mc.sr) is a trusted website run by SRC moderators and well-known members of the speedrunning community. The [mods/](https://mc.sr/mods/) page lets you download MCSR Tandem and other speedrunning mods straight from their original sources (such as Modrinth) in one place. It is not always the most up-to-date, but Tandem in specific will automatically update to its latest version.

## Navigating the Menus
The first time you launch the mod, you should see your normal Minecraft menu with a new button to the *right* of Singleplayer. Once you click it, you'll be prompted to read and accept the privacy policy. Now, any time you boot Tandem, you'll see this screen:

![Play tab](img/guide_playmenu.png)

If you want to go back to the Minecraft menu, you can always click "Back" in the top-right of your screen, or hit Esc on your keyboard.

There are 4 menus you can access from here:

### Play (default)
- Invite friends to your party by clicking the plus (+) button next to your character
- Accept an invite from your Requests
- Select between Duos or Custom
    - Duos - Queue ranked 2v2 matches against random opponents of your skill level[^6]
    - Custom - Private matches that do not count for stats. Play against your friends, try custom seed types, or host tournaments!

### Leaderboard
- See the top players by Rank
- See the fastest ranked Tandem matches

### Profile
- View your stats for both this ranked season and all-time
- Analyze your recent ranked and custom matches
- Customize your in-game quick chat
- Add information to your profile, like pronouns and a flag to represent!
- Link your Discord and Twitch

### Settings (cog icon ⚙)
- Customize your HUD
- Disable global chat
- Extra sound settings
- Other settings (like Controls) may be found in the vanilla Options menu

[^6]: Due to the limited playerbase, it is hard to find 100% fair matchups, but the system still tries its best.

