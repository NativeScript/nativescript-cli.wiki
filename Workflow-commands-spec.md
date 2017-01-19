# Prepare

`tns prepare <platform>` - prepares the platform for the specified project.

- If the specified platform is not installed, it installs it with all dependencies.
- The command checks for changes since its last run, it prepares incrementally based on the changes detected and the contents of **.nsprepareinfo** file (if it exists).
- Saves prepare context information in **platforms/&lt;platform&gt;/.nsprepareinfo** file. 

# Build

`tns build <platform>` - prepares and builds the project for specified platform.

- Prepares the specified platform incrementally.
- Builds the platform unconditionally.
- Saves build context information in **platforms/&lt;platform&gt;/build_output_folder/.nsbuildinfo** file.

| Command | Action |
| --- | --- |
| `tns build <platform>` | Builds for all connected devices/emulators of the specified platform. If there are no connected devices, builds for emulator. |
| `tns build <platform>  --emulator` | Builds for emulator. |
| `tns build <platform> --device <device_name|device_id>` | Builds the project for the specified device/emulator. |
| `tns build <platform> --forDevice` | Builds the project for generic device. |

# Deploy

`tns deploy <platform>` - prepares, builds and installs the project on specified devices.

- Prepares the specified platform incrementally.
- Builds the project if **.nsbuildinfo** is different from **.nsprepareinfo** and the changes can't be livesynced.
- Builds the project unconditionally when building for release or when the **--clean** option is set.
- The app is installed on all devices for which it is build. 
- On every device, checks whether the app with the same id and .nsbuildinfo is installed. If this is not the case, installs the app.
- If there are no connected devices (or started emulators), starts a new emulator.

# Run

`tns run <platform>` - prepares, builds, installs and starts the application on specified devices. Watches for changes.

- Executes the deploy command to deploy the app on all specified devices, then starts the livesync service.
- Exits right after starting the app when using the **--justlaunch** option.
- Doesn't watch for changes (just logs output) when using the **--no-watch** option or when building for release (using the **--release** flag).
- Passing the **--emulator** flag forces the use of an emulator. If there is no emulator started, it starts the default one for the specified platform.
- In order to rebuild the application explicitly, `--clean` option should be used.



# Emulate

`tns emulate <platform>` - prepares, builds, installs and starts the application on specified emulators. Watches for changes.

- This command behaves mostly the same way as `tns run` with the following differences:

- `tns emulate <platform> --device <emulatorId|emulatorName>` - allows starting emulator/simulator with specific image.
- `tns emulate <platform> --available-devices` - shows a table containing all connected devices and available emulators for the specified platform.

* We should consider deprecating this command and syncing its behaviour with the `run` command.

# Debug

`tns debug <platform>` - prepares, builds, installs and starts the application on specified devices. Then attaches debugger. Watches for changes.

- Executes the deploy command to deploy the app on all specified devices, then starts the livesync service and debugger.
- Just starts the debugger (without all other steps) when using the **--start** option.
- Doesn't watch for changes (just logs output) when using the **--no-watch** option.

# Livesync

`tns livesync <platform>` - prepares, builds, installs and starts the application on specified devices. Watches for changes.

- Behaves the same way as `tns run <platform>`.
- Will be deprecated in 2.5 and will be removed in 2.6. 

# Livesync workflow

- Expects that the application was already deployed on device by previous commands.
- When started, checks whether there is a **.nslivesyncinfo** file specific for the app on the specified device. If yes, checks whether it points to the latest **.nsprepareinfo**. When they are different, transfers all application files that can be livesynced. The deploy command ensures that all native files are synced when the app was build and installed.
- Starts watching for changes (exits at this point when **--no-watch** is used). When there is a change, detects whether the change requires a build or the files can be livesynced. Builds and reinstalls the app, or syncs only the changed files.
- The following changes require a full build:
   - changes in **package.json** files
   - changes in **App_Resources** folder
   - changes in **node_modules** folder if the change is within the **platforms** folder of a plugin which **package.json** file contains a **nativescript** key.
