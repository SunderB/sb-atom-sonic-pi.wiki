## Running a development version
### Setting up a dev environment
Note: this is just a rough guide
1. Install the latest versions of [Sonic Pi](https://sonic-pi.net) and [Pulsar](https://pulsar-edit.dev)
2. Install Git (and NodeJS?)
3. Clone the repository, and switch to the `dev` branch
   ```bash
   git clone https://github.com/SunderB/sb-atom-sonic-pi
   cd sb-atom-sonic-pi
   git checkout dev
   ```
4. Install package dependencies
   ```bash
   # Assuming you're inside the sb-atom-sonic-pi folder
   npm install
   ```
5. Link the package to Pulsar
   ```bash
   # Assuming you're inside the sb-atom-sonic-pi folder
   pulsar -p link --dev . sb-atom-sonic-pi
   ```

6. Start Pulsar and open the sb-atom-sonic-pi folder

7. Open another Pulsar window in Dev Mode
   ```bash
   pulsar --dev some/random/folder
   ```

Et voila! You're running a development version of the package and are ready to hack at it if you want.

### Making changes
Making changes to any Javascript code will not have an immediate effect - you need to reload the window that's in dev mode to test your changes. You (probably) should shutdown the Sonic Pi server before reloading.

## Branches
Development is done on the `dev` branch. This is so that people can manually install the stable version (from the `main` branch) if there's technical issues with publishing to the Pulsar package repo.

Specific patches which may or may not be added are developed on `patch/*` branches.