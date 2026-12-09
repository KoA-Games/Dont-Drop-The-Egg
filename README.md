# Don't Drop the Egg!

A Roblox racing game I've been working on at KoA Games. You run with a basket
of eggs, try to keep them intact, and deal with the slips and spills along the
way. Most of my work has been on how that movement feels, how the eggs behave,
and getting players from the lobby into a race.

![A running test in the Egg Race track](media/development-run.jpg)

*A character and running test from an October 2026 development build. This
later local build includes work beyond the source snapshot on `main`.*

Built with Roblox Studio and Luau, with Blender and Python for the basket
model and asset tools.

## Some of the work in here

### Slipping without losing control of the character

A slip needs to feel connected to how fast the player was moving. The
[`slip controller`](src/StarterPlayerScripts/EggSlipController.client.luau)
uses entry speed to set the slide, allows a little steering, and handles
chaining into another slippery patch. Its animation sequence goes through the
initial slip, struggle, recovery, and a short slowdown before normal movement
returns.

The delayed animation callbacks check a sequence token so an old recovery
can't take over after the character dies or resets. The temporary speed
penalty is passed to the sprint controller, which owns walking speed.

### Keeping the basket's appearance separate from its collisions

The woven basket is built in Blender, but the eggs collide with a simpler
shell inside it. That lets me change the weave and rim without making the
physics depend on every small strand.

The server's [`egg break service`](src/ServerScriptService/EggBreakService.server.luau)
tracks whether an egg has actually left the basket and checks impact conditions.
The [`basket folder`](assets/basket/README.ko.md) has the model notes, renders,
and exports; [`tools/`](tools/) has the Python build and inspection scripts.

### Moving a group into the same race

The lobby and race are separate Places. I use a versioned payload to describe
the match and its expected players.
[`MatchProtocol`](src/ReplicatedStorage/EggRaceMatchmaking/MatchProtocol.luau)
rejects duplicate users, mismatched counts, unsupported modes, and invalid
field types. [`MatchAdmission`](src/ReplicatedStorage/EggRaceMatchmaking/MatchAdmission.luau)
then checks the source Place and the payload's age.

The [`client API`](src/ReplicatedStorage/EggRaceMatchmaking/MatchmakingClient.luau)
only sends requests such as joining, cancelling, and setting readiness. It
doesn't let the client choose a start slot or submit rewards.

### Fitting the finish ceremony on different screens

[`CameraFit`](src/ReplicatedStorage/EggRaceMath/CameraFit.luau) measures the stage
and participant bounds, then calculates a camera distance that fits them below
the results banner. This avoids having to tune one camera position for each
screen shape and group size.

## Working with the source

The repo contains game snapshots, Luau source, and basket-development files.
[`default.project.json`](default.project.json) maps the source for Rojo.
The disabled [`configuration example`](examples/MatchConfig.example.luau)
shows the matchmaking settings without live Place IDs. The shared modules
alone don't create the full lobby and race service.

The [`protocol spec`](tests/MatchProtocol.spec.luau) contains assertions for a
valid match and several rejection cases. It needs the modules mapped in Roblox
Studio. The [test notes](docs/VALIDATION.md) describe the earlier checks and what
they establish; [implementation notes](docs/ARCHITECTURE.md) explain the match
and camera code in more detail.

[Joelis Jung](https://github.com/JoJoJung1011) · [KoA Games](https://github.com/KoA-Games)
