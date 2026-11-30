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

## Expanded Duos and Squads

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

Build patched CoreV2 in Release x64 and select its DLL output folder in
the launcher. Select the patched local backend folder as well. The Windows
preview bundles both components and enables the expanded defaults for new
profiles. Developer checkouts can enable the same defaults by creating an
empty file named `opennite-defaults` in the backend root.

The default requests are 199 bots in Duos and 399 in Squads, with bot team
fill enabled and a 450-second warmup for the existing paced spawner. Existing
profiles can set these values in **Core Admin → Matchmaking → Player bots**.
Leave the separate per-mode lobby **Fill** checkbox off. Queue with in-game
party fill enabled to use every seat on the human player's team.

The server expands 100-team playlists with two or four seats per team. Both
capacity targets fit inside the existing 100 engine team IDs. Check the
server log at Battle Bus departure for the actual bot count and verify
deployment, eliminations and match completion on Windows.
