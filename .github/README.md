# Aeroneus Launcher

Install and update **Stellar Blade Mod Suite** from one Windows app. Aeroneus checks the game folder, finds the matching package and asks before changing files.

## [Download Aeroneus for Windows](https://github.com/thetotaladdiction-arch/stellar-blade-control-panel/releases/download/aeroneus-v0.1.3/Aeroneus-v0.1.3.zip)

**You only need the launcher ZIP.** Aeroneus handles the mod downloads. If you already have the launcher, open **Updates**.

[Release notes](https://github.com/thetotaladdiction-arch/stellar-blade-control-panel/releases/tag/aeroneus-v0.1.3) · [Setup](#first-setup) · [Updates](#getting-updates) · [Help](#help) · [Mod guide on Nexus](https://www.nexusmods.com/stellarblade/mods/3479)

![Aeroneus Library showing Set up Mod Suite for Stellar Blade](launcher/library.png)

| Current public preview | Supported game | Mod Suite |
| --- | --- | --- |
| Aeroneus **0.1.3** | Stellar Blade **1.5.0** on Steam · build **26123051** | **2.6.12** |

## First setup

1. **Extract the whole ZIP** outside the game folder on a local NTFS drive. Name the folder containing `Aeroneus.exe` exactly `Aeroneus`. Keep all the extracted files together.
2. **Open `Aeroneus.exe`** and review the terms. Choose **Agree and continue** if you accept, then **Set up Mod Suite**.
3. **Choose game folder.** In Steam, right-click **Stellar Blade** and select **Manage → Browse local files**. Select that same folder in Aeroneus.
4. **Close the game and any open Mod Suite panel.** Choose **Install Mod Suite** or the offered update. Check the destination before confirming.
5. **Choose Open panel** to access the mod controls in a separate window. Start the game through Steam.

<details>
<summary>Show the game folder screen</summary>

![Stellar Blade setup showing the Choose game folder button](launcher/setup.png)

</details>

## Getting updates

| To update | Where to go | What to do |
| --- | --- | --- |
| Aeroneus | **Updates** | Choose **Download launcher update** when offered, then **Restart and update** when ready. |
| Mod Suite | **Stellar Blade** | Choose **Check Mod Suite** if needed, then review and confirm the offered version. |

Aeroneus checks for releases automatically. You decide when to install. A new game patch may need a compatible Mod Suite release before installation is available.

## Help

<details>
<summary><strong>Which file do I download?</strong></summary>

Choose **Aeroneus-v0.1.3.zip**. Aeroneus downloads the correct first-install or update package. The green **Code** menu and GitHub’s **Source code** archives are for developers.

</details>

<details>
<summary><strong>The launcher won’t open after extraction</strong></summary>

If Windows named the extracted folder `Aeroneus-v0.1.3`, rename that folder to `Aeroneus`. Check that you have `Aeroneus\Aeroneus.exe` and `Aeroneus\_internal`. Open the extracted app from there. Keep the filename `Aeroneus.exe` unchanged.

</details>

<details>
<summary><strong>I moved the game or Aeroneus can’t find it</strong></summary>

Open **Stellar Blade → Change game folder**. Pick the folder Steam opens through **Manage → Browse local files**. If the game just updated, let Steam finish first. If Aeroneus reports an unsupported build, check the build listed above before trying again.

</details>

<details>
<summary><strong>I already installed the mod manually</strong></summary>

Select the existing game folder and let Aeroneus check it. If it reports a conflict, keep your files in place and review the warning. Use the [Mod Suite support page](https://www.nexusmods.com/stellarblade/mods/3479?tab=posts) for help with your setup.

</details>

<details>
<summary><strong>An update was interrupted</strong></summary>

Close the game, reopen Aeroneus from the same folder and follow the recovery notice. Use **Updates** for launcher recovery or **Stellar Blade** for Mod Suite recovery. Keep the previous version and backup files until the issue is resolved.

</details>

For launcher problems, [report an issue](https://github.com/thetotaladdiction-arch/stellar-blade-control-panel/issues/new?template=launcher.md). Include the error message and hide private details in screenshots.

## Source and older versions

The launcher ZIP includes `Aeroneus-source-kit.zip` and license notices. The repository’s [Mod Suite 2.6.11 source snapshot](https://github.com/thetotaladdiction-arch/stellar-blade-control-panel/tree/v2.6.11) is preserved for source review. See [release history](https://github.com/thetotaladdiction-arch/stellar-blade-control-panel/releases) for earlier launcher previews.
