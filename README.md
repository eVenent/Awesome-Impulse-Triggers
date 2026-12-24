# [Awesome Impulse Triggers](https://github.com/eVenent/Awesome-Impulse-Triggers/) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
>This list is a collection of tools, projects, images and resources conforming to the [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md).

Feel free to **contribute** / **star** / **fork** / **pull request**. Any **recommendations** and **suggestions** are welcome.

--------------------

## Table of contents
- [About](#about)
    - [How They Work](#how-they-work)
    - [Key Benefits](#key-benefits)
- [Supported Games](#supported-games)
- [Tools](#tools)
    - [Free](#free)
    - [Premium](#premium)
- [API](#api)
- [Mods](#mods)
- [Demo](#demo)
- [Information](#information)

--------------------

## About
> Impulse triggers are dedicated vibration motors built directly into the left and right triggers (LT and RT) of modern Xbox controllers, introduced with the Xbox One gamepad. Alongside the two main grip motors, these four independent rumble motors give players localized tactile feedback right at their fingertips.
>
> Wiki Link: [Xbox Wireless Controller — PCGamingWiki](https://www.pcgamingwiki.com/wiki/Controller:Xbox_Wireless_Controller)

### How They Work
Unlike standard controller rumble that shakes the entire shell, impulse triggers send targeted vibrations to each trigger independently:
- **Braking and Acceleration**: Feel tire lockup or ABS pulsing in the left trigger while sensing wheelspin in the right trigger during racing games.
- **Weapon Recoil**: Experience rapid, localized pulses in the firing trigger that match a weapon's rate of fire.
- **Environmental Cues**: Notice subtle directional feedback from explosions, impacts, or surface changes.

### Key Benefits
- **Directional Feedback**: Separate left and right motors communicate which side of your character or vehicle is reacting.
- **Granular Immersion**: High-frequency trigger pulses deliver subtle sensations without overpowering the main grip motors.
- **Broad Hardware Support**: Supported across official Xbox One/Series gamepads and licensed third-party controllers (such as 8BitDo, GameSir, and Asus ROG models).

--------------------

## Supported Games:
* [Assetto Corsa](https://github.com/Akeyroid7/a7-impulse)
* [BeamNG.drive](https://github.com/Naykitin/xbox-impulse-triggers-beamng)
* [EA Sports WRC](https://github.com/henry-flynn/EAWRC_Trigger_Haptics)
* [Forza Horizon 4 (Steam)](https://community.pcgamingwiki.com/files/file/3874-forza-horizon-4-steam-version-gamepad-trigger-rumble/)
* [Grand Theft Auto V](https://github.com/MestreWalla/GTAV-Real-Impulse-Triggers-MOD/)

» [List of games that support Xbox One impulse triggers](https://www.pcgamingwiki.com/wiki/List_of_games_that_support_Xbox_One_impulse_triggers#google_vignette)

--------------------

## Tools
#### Free
- [PadForge](https://github.com/hifihedgehog/PadForge) - Input remapper that supports Xbox trigger motor output and audio-to-rumble routing.
- [Steam Input](https://partner.steamgames.com/doc/features/steam_controller) - Enables impulse trigger support via Windows.Gaming.Input when the Xbox Extended Feature Support driver is installed.
- [X1nput](https://github.com/araghon007/X1nput) - XInput hook that translates standard controller vibrations into trigger rumble for older games.
- [Special K](https://github.com/SpecialKO/SpecialK) - Converts native impulse trigger signals into DualSense adaptive trigger vibrations.

#### Premium
- [reWASD](https://www.rewasd.com/) - Controller mapper with impulse trigger support and customizable vibration profiles for supported gamepads.

--------------------

## API
- [Windows.Gaming.Input (WGI)](https://learn.microsoft.com/en-us/uwp/api/windows.gaming.input.gamepadvibration) - Official WinRT API exposing `LeftTrigger` and `RightTrigger` motor values.
- [Microsoft GameInput](https://learn.microsoft.com/en-us/uwp/api/windows.gaming.input) - Modern Microsoft input API supporting independent trigger vibration across PC and Xbox.
- [SDL Gamepad API](https://github.com/libsdl-org/SDL) - Cross-platform C library supporting Xbox impulse triggers via HIDAPI.
- [XGameInput](https://github.com/xan105/XGameInput) - Modern gamepad API built on top of SDL3 with an XInput-inspired C/C++ syntax that exposes Xbox impulse trigger motors (`LeftTriggerSpeed` / `RightTriggerSpeed`).

--------------------

## Mods
- [A7-Impulse](https://github.com/Akeyroid7/a7-impulse) - Assetto Corsa Lua mod that drives Xbox impulse triggers using tire slip telemetry.
- [TriggerBridge (BeamNG)](https://github.com/Naykitin/xbox-impulse-triggers-beamng) - Translates BeamNG.drive wheel slip and ABS/TC data into independent trigger rumble.
- [Ally-Impulse](https://github.com/naturale0/Ally-Impulse) - Decky Loader plugin adding impulse trigger support on SteamOS.
- [EAWRC_Trigger_Haptics](https://github.com/henry-flynn/EAWRC_Trigger_Haptics) - Out-of-process UDP telemetry engine using Windows GameInput to drive Xbox impulse triggers and 4-motor haptics in *EA Sports WRC*.
- [Rumblify ModKit](https://github.com/lunati228/Rumblify-ModKit) - Multi-language modding SDK (Python, C#, C++, Lua) for sending custom trigger and haptic events to the Rumblify app on Xbox, DualSense, and Flydigi controllers.

--------------------

## Demo
- [SDL testcontroller](https://github.com/libsdl-org/SDL/blob/main/test/testcontroller.c) - Official SDL test tool that demonstrates trigger rumble via `SDL_RumbleGamepadTriggers`.
- [GamepadVibration (WGI Guide)](https://learn.microsoft.com/en-us/windows/uwp/gaming/gamepad-and-vibration#vibration-and-impulse-triggers-overview) - Official Microsoft code examples for driving `LeftTrigger` and `RightTrigger` motors with `Windows.Gaming.Input`.
- [Deadzone](https://github.com/hammadxcm/playstation-controller-tester) - Browser-based gamepad tester with live impulse trigger feedback.

--------------------

## Information
- [PCGamingWiki: Impulse Triggers](https://www.pcgamingwiki.com/wiki/List_of_games_that_support_Xbox_One_impulse_triggers) - Hardware compatibility notes, polling rate limits (250–500 Hz), and full game table.
- [GameInput Hardware Interfaces](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/input/hardware/input-hardware-interfaces) - Official documentation on Game Input Protocol (GIP) and device mappings.

--------------------

## License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [eVenent](https://github.com/eVenent/) has waived all copyright and related or neighboring rights to this work.
