# How to build TWRP for LG G7 ThinQ:

## Requirements:

- git
- repo
- bash

### Setup
Setup this repo according to the readme file in a folder (switch to android-8.1 in the branch selection):

- `https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni`
	- `repo init --depth=1 -u git://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-8.1`
	- `repo sync`

- create the folders in the repo folder:
	- `mkdir -p device/lge/`

- go into that directory and get the oneplus 6 source code:
		- `git clone https://github.com/TeamWin/android_device_oneplus_enchilada judy`
	- replace every mention of 'enchilada' with 'judy' in the corresponding directory:
		- `sed -i 's!enchilada!judy!' *`
	- replace the kernel in prebuilt/ with the lgg7 kernel:
		- `wget https://github.com/sellerie98/android_device_lge_judy/raw/android-8.0/prebuilt/Image.gz-dtb -O prebuilt/Image.gz-dtb`

- go back to the twrp repo folder:
	- `cd ../../..`
- It is preferred to use a bash shell (not e.g. zsh or sh), if you run a custom shell, also run:
	- `exec bash`

After that run:
- `lunch omni_judy-eng`
- `export ALLOW_MISSING_DEPENDENCIES=true`
- `LC_ALL=C make bootimage -j$` (where $ is the number of cores the device you're building on +1)

- The built image is then in out/target/lge/judy/boot.img and should boot into TWRP when choosing factory reset on boot via the button press combination.