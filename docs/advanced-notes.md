# RogueHUD advanced notes

These notes cover behavior that is useful when configuring or maintaining RogueHUD. Start with the [README](../README.md) for installation and first use.

## Cooldowns and combat cues

RogueHUD reads the game's Cooldown Manager Essential and Utility categories, including their order. If a category cannot be read, it uses a known-spell rogue fallback. The Utility fallback places the highest learned Stealth rank last; hiding any Stealth rank ID suppresses that fallback icon. Readable game categories and custom lists keep their configured order. Cooldown icons are display only.

When learned, Riposte joins Essential regardless of the selected cooldown source. It appears during its cooldown or when the client reports it usable after a parry, then releases its slot when neither applies. **Show cues** controls its red opportunity border. Hidden spell IDs can suppress the icon; the row's ready and cooldown opacity settings do not affect it. A proc the client does not report as usable may not appear.

The **Cues** page sets separate Slice and Dice and Rupture warning thresholds. An active aura shows whole seconds remaining. Its border turns red below the threshold and stays red after expiry until the target changes or dies.

## Bars and castbar

The **Bars** page controls the HUD's bar order and visibility. Health is hidden by default. **Reset Order** restores the default sequence without resetting other settings. RogueHUD hides the matching Blizzard melee swing bar for each visible RogueHUD swing lane; the ranged swing bar has its own toggle.

The separate player castbar follows the HUD's width and scale and sits below it by default. While RogueHUD and its castbar are enabled, it replaces the game's player castbar; disabling either restores the game castbar.

The energy bar changes color in Stealth and during a readable Vanish aura. The health bar can show a combat gradient. Separate side icons indicate combat and PvP flag status. All three cues can be configured independently.

## Poisons, profiles, and sounds

Poison badges show the highest usable rank in your bags. Left click applies a poison to the main hand; right click applies it to the off hand. RogueHUD learns a poison family's temporary weapon enchant ID after observing a successful badge application. Until it can identify an existing enchant, weapon status shows `enchant ?` with its remaining time. If the carried rank changes in combat, the secure badge action updates when combat ends.

The **Profiles** page stores named profiles and supports `RHUD1:` export and import codes. These profiles are independent of ForeverCatLitter. The **Sounds** page accepts semicolon-separated rules in the form `spell ID,success|start,path,channel`; sound files must be accessible in the game folder.

## Releases and bundled fonts

Releases are built from `vX.Y.Z` Git tags. The tag must match `## Version` in `RogueHUD.toc`. GitHub Actions packages the addon and publishes it to GitHub Releases. With the `CF_API_KEY` repository secret, the packager also uploads tagged versions to CurseForge. Wago imports GitHub releases through its release webhook.

The bundled static Inter font files come from the [official Inter 4.1 release](https://github.com/rsms/inter/releases/tag/v4.1). Their copyright notice and license are in [Media/Fonts/LICENSE-Inter-OFL.txt](../Media/Fonts/LICENSE-Inter-OFL.txt). When LibSharedMedia has a font registered under a matching Inter name, RogueHUD uses that registration; otherwise the bundled files keep the addon independent of it.
