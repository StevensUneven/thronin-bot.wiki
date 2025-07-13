> **⚠️ Before proceeding, ensure you’ve followed the [🔗Installation Guide](https://github.com/StevensUneven/thronin-bot/wiki/Install-Guide).**

## **Prerequisites**

**Disable Overlays & Post Processing**

> ⚠️ Turn off any overlays or post-processing effects (e.g., Nvidia RTX Dynamic Vibrance, AMD Radeon Enhancements).
>

**Set Windows Desktop Scale & Layout to 100%**

- Right-click on an empty area of your desktop.
- Select **Display settings**.
- Under **Scale and layout**, set it to **100%**.

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-windows-dpi.png)

## **Throne and Liberty Settings**

**Set Default Settings**

- Inside **Throne and Liberty**, navigate to **Options** and select **Reset All**. This is critical as Thronin is designed to work with default key bindings.

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-reset-all.png)

**Reset the HUD**

- Inside **Throne and Liberty**, navigate to **Main Menu (F11)** and select **Edit HUD**. From there select the **Reset** button twice. It's also good practice to restart Throne and Liberty after this. This is critical as Thronin is designed to work with the default HUD.

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-edit-hud.png)

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-reset-hud.png)

**Graphics Tab – Screen**

> 💡 *1920 x 1080 only supported monitors larger than 1080, for example 2K*
>

> ♿ *If using 1920 x 1080, change Tier size to 1.*
>

> ⚠️ *Do not use HDR*
>

- Screen Mode: Windowed
- Resolution: 1280 x 720
- Frame Rate Limit: 30 FPS
- Brightness: 0.3 (**Uncheck Apply HDR!**)
- Resolution Scale: 100%
- Disable all Nvidia, AMD, Super Resolution, and Enhancements

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-graphics-tab-screen.png)

**Graphics Tab – Quality**

> ♿ *(Optional: Increase View Distance & Character Count for better visuals, but not required.)*
>

- Quality: Low

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-graphics-tab-quality.png)

**Accessibility Tab – Screen**

> ♿ *If using 1920 x 1080, change Tier size to 1.*
>

- HUD UI Size: Tier 3

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-accessibility-tab-screen.png)

**Accessibility Tab – Controls**

- Disable Use Shake Effects

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-config-accessibility-tab-controls.png)


**Gameplay Tab – Controls**

- Switch Control Mode to "Classic"
- Disable Queue Skills
- Enable Auto-Move within Range to Attack Target
- Enable Auto-Move within Range to Use Beneficial Skills
- Enable Aimed Skills Lock-on Current Target
- Enable Snap-On Targeting for Ground / Directional Skills

    ![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119530966/c1331ef5b59f4d35ade85079d11f0e5e/e30%3D/1.png?token-hash=vlumf4nVByUNi_sbZ_yIa3jcc1XDQ6FLFsqnNVvaQZ8%3D&token-time=1753660800)


**Gameplay Tab – Character**

> ⚠️ *Leave everything else as default.*
>

- Disable Show My Detailed Health and Mana Info

    ![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119530966/a2270c5b80f940d6ac6edacd228455f9/e30%3D/1.png?token-hash=WPadNNf-xly_NUZc6Jm8uyKE_NANI14HgUcbCMqYbrY%3D&token-time=1753660800)


**Gameplay Tab – Target**

- Target Selection Method: Search by Order of Priority 1
- Auto Target Nearest Enemy when Attacking without a Target: Enabled

    ![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119530966/a6a1eff8a33d426ca33bb1248f412ee0/e30%3D/1.png?token-hash=xdR4Bpcwk3sMC7TRnivzCOG1QxoHucG4uFubbzvjonA%3D&token-time=1753660800)

    > 💡 For optimal bot functionality, use the following settings:
    >
    > - ✔️ Priority 1: Attacking Players
    > - ✔️ Priority 2: Attacking Monsters
    > - ❌ Priority 3: Feud Players
    > - ❌ Priority 4: Hostile Players
    > - ✔️ Priority 5: Elite & Boss Monsters
    > - ✔️ Priority 6: Resistance Contract Monsters
    > - ✔️ Priority 7: Guild Contract Monsters
    > - ❌ Priority 8: Aggressive Monsters
    > - ❌ Priority 9: Non-Aggressive Monsters
    > - ❌ Priority 10: Nearby Monsters & Objects
    >
    > *Your targeting preferences may vary.*
    >


**Gameplay Tab – Content**

> ⚠️ *Leave everything else as default.*
>

- Uncheck “Fix Camera while Fishing”

    ![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119530966/c282c0e44f504d03bf9f63c64042cb77/e30%3D/1.png?token-hash=7OknxVfrV2dx3HvyjRwBrBXZqyahBQ8O-qXMDb6ErP8%3D&token-time=1753660800)


**Shortcuts Tab**

> ⚠️ *Leave everything else as default.*
>

- Remove Swap Weapon (Y). (*Prevents menu interference.*)

    ![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119530966/e57c2e792d5b4546a23a2bf0f71072ae/e30%3D/1.png?token-hash=bdttwGxRq4XDkiBkj0nVF_T2ZwXhGfAZR20_ZRRYp5A%3D&token-time=1753660800)


## **Verifying Thronin is Configured Correctly**

- **Reset Thronin settings to default** OR delete the **cache folder** for a fresh start.
- **Launch Throne and Liberty** and ensure your character is in a **safe zone**.
- **Start Thronin** and allow it some time to initialize.
- **Monitor the overlay** in the bottom left of the game window:
    - It should update multiple times.
    - Eventually, it should **detect the safe zone**.
- If everything checks out, **you’re good to go!** 🎮