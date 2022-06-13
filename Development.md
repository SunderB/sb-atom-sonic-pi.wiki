## Running a development version
### Setting up a dev environment
Note: this is just a rough guide
1. Install the latest versions of [Sonic Pi](https://sonic-pi.net) and [Atom](https://atom.io)
2. Make sure Atom's command line tools are enabled (so we can use the `apm` command)
3. Install Git (and NodeJS?)
4. Clone the repository, and switch to the `dev` branch
   ```bash
   git clone https://github.com/SunderB/sb-atom-sonic-pi
   cd sb-atom-sonic-pi
   git checkout dev
   ```
5. Install package dependencies
   ```bash
   # Assuming you're inside the sb-atom-sonic-pi folder
   npm install
   ```
6. Link the package to Atom
   ```bash
   # Assuming you're inside the sb-atom-sonic-pi folder
   apm link --dev . sb-atom-sonic-pi
   ```

7. Start Atom and open the sb-atom-sonic-pi folder

8. Open another Atom window in Dev Mode
   ```bash
   atom --dev some/random/folder
   ```

Et voila! You're running a development version of the package and are ready to hack at it if you want.

### Making changes
Making changes to any Javascript code will not have an immediate effect - you need to reload the window that's in dev mode to test your changes. You (probably) should shutdown the Sonic Pi server before reloading.

## Branches
Development is done on the `dev` branch. This is so that people can manually install the stable version (from the `main` branch) via apm if there's technical issues with publishing to atom.io.

Specific patches which may or may not be added are developed on `patch/*` branches.