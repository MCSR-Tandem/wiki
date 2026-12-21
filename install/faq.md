# Frequently Asked Questions / Troubleshooting
> [!TIP]
> Use the table of contents or Ctrl+F to quickly navigate this page.

Most of the information on this page is specific to getting started with MCSR Tandem. For general 1.16.1 speedrunning resources, please see:
- [MCSR Ranked Wiki](https://wiki.mcsrranked.com) 
- [Minecraft Java Speedrunning](https://www.minecraftspeedrunning.com/home)
- [Frontcage](https://frontcage.com)
- [Couriway's Metafy Guide](https://metafy.gg/guides/view/ultimate-minecraft-speedrun-guide-cIzfjeTmwOm)[^1]

[^1]: Login is no longer required!

## Where can I find information about MCSR Tandem?
- Website: https://mcsrtandem.com
- Discord: https://mcsrtandem.com/discord

## Which operating systems can I use?
Windows, macOS, and Linux[^2] are all supported.

[^2]: YMMV on Raspberry Pi.

## How do I access the closed beta?
See [the setup guide](/Install/Setup).

## When is MCSR Tandem leaving closed beta?
The open beta is expected to start at the end of the year, with a rank reset and the removal of the whitelist system.

## When is MCSR Tandem coming to Modrinth?
[It already is!](https://modrinth.com/mod/mcsr-tandem) You will still have to whitelist through our Discord for the time being.

## I filled out the form, how do I check my position in the waitlist/queue?
As long as the playtest has open slots, the whitelist is near instant (~1 minute to process). Please double-check that you filled out the form properly and that ALL of the following is true:
1. You are in the Discord server as of submitting.
2. You typed your unique @username, **not** your display name/nickname.
3. You answered the math problem correctly. (A calculator is allowed)

You are free to resubmit the form and try again if not.

## I used to be whitelisted, but now I'm not. Can I get back in?
Yes! There used to be a 5-day inactivity prune to make room for new testers, but you are not banned. Please simply repeat the whitelist process to regain access.

## Will there ever be voice chat?
No, there are no plans of any kind to add in-game voice chat. However, there is a configurable Quick Chat wheel that can be accessed by holding B (default key) in-game, and the Tandem Discord server has an LFG channel and private VCs.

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

### If you're seeing "Mod discovery failed", your antivirus might've blocked MCSR Tandem from downloading. 

Check your browser's download history to see if you can allow/keep it, or try a different web browser.

!["ModResolutionException: Mod discovery failed!"](img/error_discoveryfailed.png)

## My mod is stuck on "Connecting..."
If you're able to access the MCSR Tandem website on the same device/network, then it's most likely that your internet service provider is blocking the in-game connection. You either have to use a VPN or contact them to unblock it.

If you're also unable to access the website, try changing your computer's DNS resolvers to Cloudflare (1.1.1.1) using the guides below.
- [Windows](https://developers.cloudflare.com/1.1.1.1/setup/windows/)
- [macOS](https://developers.cloudflare.com/1.1.1.1/setup/macos/)
- [Linux](https://developers.cloudflare.com/1.1.1.1/setup/linux/)

## What does "WebRTC isn't available on this platform" mean?
Windows might be blocking a required library. In Windows Security, go to App & browser control and ensure that Smart App Control is turned off.

## I can't see my teammate's eye measurements / NinjaSync isn't working!
Make sure the player measuring the eye has API enabled in their Ninjabrain Bot settings (Under the Advanced tab).

![](img/guide_ninjabrainapi.png)

If it still doesn't work, make sure the other player has either "Show on HUD" (in-game overlay) or "Pop-out window" (separate window) enabled under the NinjaSync tab in their MCSR Tandem settings.

![](img/guide_ninjasync.png)

## I have API enabled, but now there's a massive Ninjabrain Bot overlay on my screen!
This is most likely caused by Toolscreen. You can turn it off in Basic -> General by disabling "Ninjabrain Bot Overlay (API)," or in Advanced -> Overlays -> Ninjabrain Bot by unchecking "Enable overlay." Neither of these settings will affect the typical image overlay.

## I have API enabled, but NinjaSync still doesn't work?
First, make sure that the player doing the measuring is the one with it enabled. You can avoid worrying about this by both enabling the API and leaving Ninjabrain Bot open.

If it still doesn't work, another program may be using the same port as Ninjabrain Bot's API. If restarting both NBB and your MCSR Tandem instance doesn't help, the second easiest way to resolve it is to restart your PC.

## Reporting Bugs and Giving Feedback
Bugs will be expected during the beta phase, but **don't** ignore them! To report a bug, create a thread in [#mod-bug-reports](https://discord.com/channels/1567936318644953279/1572462717313482874) providing your logs, an explanation of the bug, and (if possible) a screen recording or screenshot. 

If you have a suggestion to improve MCSR Tandem, post it in [#tester-suggestions](https://discord.com/channels/1567936318644953279/1575373319442800750).

If you're still having issues with the mod, ask in [#public-help](https://discord.com/channels/1567936318644953279/1575373548028035132).
