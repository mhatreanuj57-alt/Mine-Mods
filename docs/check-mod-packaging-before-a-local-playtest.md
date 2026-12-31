# Check mod packaging before a local playtest

## Match the truck loader

Compare the launcher profile with the Transport Truck requirement in the root README.

Use Minecraft 1.20.1 and Forge 47.3 or a compatible later 47.x build for this module.

## Isolate module builds

Inspect settings.gradle inside the target module before starting a build.

Record the working directory and artifact name. The root project builds the jetpack.

## Check Create dependency resolution

For the missilesnukes module, compare the declared Create dependency against the test profile.

Resolve missing mod messages before debugging rendering. Keep existing worlds out of this check.

## Inspect packaged asset paths

List the contents of a locally built jar and locate the model and texture directories.

Compare each reference with the exact case of its packaged filename. Windows may hide local case errors.

## Record a clean startup baseline

Launch a fresh profile with one target module and its dependencies. Stop at the title screen.

Save the loader version and first mod-related error before combining modules.
