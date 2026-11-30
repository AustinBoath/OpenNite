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
3. Build the launcher with `dotnet build Core-Launcher.slnx` using the .NET 10 SDK.
4. In the launcher's setup, select **Run my own backend** and **Use my own
   Core-Backend folder**. Choose `upstream/Core-Backend`.
5. Enable **Use my own Core DLL folder** and choose the folder containing
   the x64 Release build outputs from step 2. Add your Fortnite 1.9 installation
   and use **Play** to validate the baseline.

The folder settings are existing Core Launcher features. A clean checkout
still uses the inherited managed component defaults unless you select the
local folders. This is a developer setup. It has no OpenNite installer yet.

## Experimental 200-player Duos

Apply these patches from the OpenNite root before building the components above.
Use a clean checkout of the pinned submodules.

```powershell
git submodule update --init --recursive
git -C upstream/Core-Backend apply ../../patches/core-backend-duos-population.patch
git -C upstream/CoreV2 apply ../../patches/corev2-duos-population.patch
Push-Location upstream/Core-Backend
npm ci
node --test tests/bot-modes.test.js
Pop-Location
```

Build the patched CoreV2 in Release x64 and select its DLL output folder in
the launcher. Select the patched local backend folder as well. Under
**Matchmaking → Player bots** in Core Admin, turn on **Force player AIs** and
**Fill players' teams with bots**, leave the Duos mode's separate lobby **Fill**
checkbox off, and set the Duos row to 199. Queue Duos with your in-game party
fill enabled. Use at least 180 seconds of warmup for the first run.

The target with one human is 198 opponents and one bot teammate across the
existing 100 teams of two. The request above 100 enables the expanded capacity
when the server reports a 100-by-2 playlist. Solo and other modes keep their
existing capacity rules. The backend tests cover the saved Duos setting and
warmup payload. Check the server log at Battle Bus departure for actual bot
count, then verify deployment, eliminations and match completion in Fortnite
1.9 on Windows.
