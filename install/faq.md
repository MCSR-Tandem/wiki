# Frequently Asked Questions / Troubleshooting
Most of the information on this page is specific to getting started with MCSR Tandem. For general speedrunning resources, please see:
- [MCSR Ranked Wiki](https://wiki.mcsrranked.com) 
- [Minecraft Java Speedrunning](https://www.minecraftspeedrunning.com/home)
- [Frontcage](https://frontcage.com)
- [Couriway's Metafy Guide](https://metafy.gg/guides/view/ultimate-minecraft-speedrun-guide-cIzfjeTmwOm)[^1]

[^1]: Login no longer required!

## Where can I find information about MCSR Tandem?
- Website: https://mcsrtandem.com
- Discord: https://mcsrtandem.com/discord

## How do I access the closed beta?
Fill out the form in [#mod-playtest-info](https://discord.com/channels/1567936318644953279/1573171228183765003) in the Discord! If you do it correctly, you'll gain access to tester channels as soon as a slot opens up.

## How do I setup the mod?
Once you have access, read [#tester-info-IMPORTANT](https://discord.com/channels/1567936318644953279/1572084297152864296). It will guide you through whitelisting your Minecraft account, as well as provide a link to the mod download. 

## Which operating systems can I use?
Windows, macOS, and Linux[^2] are all supported.

[^2]: YMMV on Raspberry Pi.

## When is MCSR Tandem leaving closed beta?
The open beta is expected to start at the end of the year, with a rank reset and the removal of the whitelist system.

## When is MCSR Tandem coming to Modrinth?
The mod submission is under review for the time being.

## I'm getting an "Incompatible mods found" error!
### If the error mentions any of these mods, try disabling or uninstalling them:
- MCSR Ranked
- Glacier
- MCSR Fairplay
- SeedQueue
- Lazy Stronghold
- Chunkumulator

### If it mentions these mods, make sure they're up to date:
- Atum (2.6+ required)
- StandardSettings (2.3+)
- AntiResourceReload (1.2.1+)
- SpeedRunIGT (15.1+)

### If it mentions "Java HotSpot (TM)" or "java 8", update your instance's Java to 17+.
Use the respective guide for your launcher:
- [Prism Launcher](https://youtu.be/aaxASwZUPkQ?t=29)
- [MultiMC](https://youtu.be/WGFEMkWilK0)
- [Modrinth](https://youtu.be/XeVKnvYEVSg)
- [MCSR Launcher](https://gist.github.com/maskersss/ee30ca16d33e7b8bb51e246ff62c83d6)

### If it says to "Replace mod 'Fabric Loader' with a version {X} or later", update Fabric like so in Prism/MultiMC:
![Tutorial on updating Fabric for Prism](img/guide_fabricloader.png)
### If you're seeing a lot of red X's and big blocks of text, your antivirus might've blocked MCSR Tandem from downloading. 

Check your browser's download history to see if you can allow/keep it, or try a different web browser.
!["ModResolutionException: Mod discovery failed!"](img/error_discoveryfailed.png)

## What does "WebRTC isn't available on this platform" mean?
Windows might be blocking a required library. In Windows Security, go to App & browser control and ensure that *Smart App Control* is turned off.

## My mod is stuck on "Connecting..."
If you're able to access the MCSR Tandem website on the same device/network, then it's most likely that your ISP is blocking the in-game TCP connection. You either have to use a VPN or contact them to unblock it.

If you're also unable to access the website, try changing your computer's DNS resolvers to Cloudflare (1.1.1.1) using the guides below.
- [Windows](https://developers.cloudflare.com/1.1.1.1/setup/windows/)
- [macOS](https://developers.cloudflare.com/1.1.1.1/setup/macos/)
- [Linux](https://developers.cloudflare.com/1.1.1.1/setup/linux/)

## Reporting Bugs and Giving Feedback
Bugs will be expected during the beta phase, but **don't** ignore them! To report a bug, create a thread in [#mod-bug-reports](https://discord.com/channels/1567936318644953279/1572462717313482874) providing your logs, an explanation of the bug, and (if possible) a screen recording or screenshot. 

If you have a suggestion to improve MCSR Tandem, post it in [#tester-suggestions](https://discord.com/channels/1567936318644953279/1575373319442800750).

If you're still having issues with the mod, ask in [#public-help](https://discord.com/channels/1567936318644953279/1575373548028035132).
