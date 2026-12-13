# CBackup

> The CLI is called `cb`

When i distro hop, i'm tired of losing data, or delaying the distro-hopping because backing up is a bothersome process (looking for what to save, where it is, running all the cp -r commands, getting them wrong because that's what i do), saving `node_modules` by accident.... Plus, forgetting what i have installed is a hassle when i configure my new operating system.

So i've thought about making a series of simple, configurable CLI save-scripts that are easy to call and tweak to save everything that needs to be saved on your computer

## Scope

For the very first version of this CLI tool, i will limit it to **Arch Linux / Arch based distros** since it's what i know best and daily-drive. If i make it a convincing tool, and that it is relevant, i will try to expand it to *Debian-and-RHEL*-based operating systems.

## How it will work

The tool will be built to be mostly **config-file-driven**, meaning that most of its behaviour will be defined in a singular configuration file.

The flow will be :

1. The user either writes or generates a config file from the CLI
2. The user tries to save something
3. A parser reads the generated config file (or throws if there isn't any)
4. If there is any error, it should be thrown before any operation
5. Once the parser understood what it should do, it will either call a collection of bash scripts, execute other util files (in the language of the parser / non-bash language) or a mix of both following what the parser finds.
6. copies of directories / files should be copied / moved where the parser finds backups should go (or hardcoded default location if undefined, in which case it is loudly said in the terminal, or as a notification via `notify-send`)



## Features

### without config
- Saving the .config directory
- **Generating** a written list of every **user installed** packages

### with config
- Changing the save directory
- Save custom directories thanks to a list
- Exclude directories from being saved (by name, regex not supported)
	- General exclude list
	- Directory only exclude list