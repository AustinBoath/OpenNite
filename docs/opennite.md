# OpenNite development

OpenNite starts from PongooDev's Core Launcher. The repository pins the
[Core Backend](https://github.com/PongooDev/Core-Backend) and
[CoreV2](https://github.com/PongooDev/CoreV2) source as Git submodules under
`upstream/`. Each project retains its own history and licence. Use a compatible
Fortnite installation you already have. The repository contains source code.

## Windows development setup

1. From the root of your OpenNite checkout, run
   `git submodule update --init --recursive`.
2. Build the x64 Release configuration in `upstream/CoreV2/Core.sln` with
   Visual Studio. See the CoreV2 README for the required C++ workloads.
3. Build the launcher with `dotnet build Core-Launcher.slnx` using the .NET
   SDK specified in `global.json`.
4. In the launcher's setup, select **Run my own backend** and **Use my own
   Core-Backend folder**. Choose `upstream/Core-Backend`.
5. Enable **Use my own Core DLL folder** and choose the folder containing
   the x64 Release build outputs from step 2. Add your Fortnite 1.9 installation
   and use **Play** to validate the baseline.

The folder settings are existing Core Launcher features. A clean checkout
still uses the inherited managed component defaults unless you select the
local folders. This is a developer setup. It has no OpenNite installer yet.

## First gameplay milestone

Track the requested match capacity separately from the requested bot count.
Backend validation in `src/matchmaking/botmodes.js` caps per-mode counts at
100. The gameserver independently calculates capacity and the desired bot
population in `CoreAthenaBotManager.cpp`. Include the launcher, backend and
gameserver in the verification, along with playlist and team allocation.

Use Fortnite 1.9 for the baseline. Verify that 199 bots persist after
reopening settings, then measure warmup time and count participants that
actually enter the match. Compare rapid spawning with the original warmup
behaviour. The release target is one human and 199 functioning bots.
