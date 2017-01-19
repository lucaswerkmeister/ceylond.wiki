Release process for ceylond 1.0.0, based on [`ceylon.ast` (1.3.1)](https://github.com/ceylon/ceylon.ast/wiki/Release-process/819b147dd7d90e1e53cdc3195934f865b1ba546a).

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Start with the reproducible build script from `ceylon.ast` 1.3.1, and adapt it heavily (update existing variables, separate variables for language and project version, new variables for GitHub repository user and name, and more). The result can be found [here](https://gist.github.com/lucaswerkmeister/1de294ea6f52223cd524eb37e3d19477).

Take the `Debian-Jessie-ceylondeps-1.3.1` container from the `ceylon.formatter` and `ceylon.ast` release and make sure it’s up to date.

```sh
sudo machinectl read-only Debian-Jessie-ceylondeps-1.3.1 false
time sudo systemd-nspawn -M Debian-Jessie-ceylondeps-1.3.1 /bin/sh -c 'apt update && apt upgrade --yes'
sudo machinectl read-only Debian-Jessie-ceylondeps-1.3.1 true
```

Clone the container into a persistent container for the release.

```sh
sudo machinectl clone Debian-Jessie-{ceylondeps-1.3.1,ceylond-1.0.0}
```

Edit the build script to add an exit just before the “compare checksums” step, and to add a `version-` qualifier to the `git checkout` line, since the real tag hasn’t been created yet. (Don’t forget to push the `version-` branch if you haven’t done it yet.) Run it in the container. (At this point, I noticed I didn’t have Ant build files yet, and added them.)

```sh
time sudo systemd-nspawn -M Debian-Jessie-ceylond-1.0.0 /bin/bash < build
```

Enter the container.

```sh
sudo systemd-nspawn -M Debian-Jessie-ceylond-1.0.0
```

Build the documentation.

```sh
cd /opt/ceylond
ceylon doc de.lucaswerkmeister.ceylond.{core,recordBased,packetBased,daemonizeProgram}
```

Create a Herd upload. Upload everything with `ceylon copy`.

```sh
ceylon copy --out https://modules.ceylon-lang.org/uploads/85617/repo/ --user lucaswerkmeister --pass 'XXX' --all de.lucaswerkmeister.ceylond.{core,recordBased,packetBased,daemonizeProgram}/1.0.0
```

Remove the `package.json` files (but watch out for [ceylon/ceylon-herd#271](https://github.com/ceylon/ceylon-herd/issues/271)!).

Verify that the upload contains everything and has no warnings.

Edit the build script to change the repo URL to the upload’s public URL, and remove the exit. Run it in an ephemeral version of the container.

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Jessie-ceylondeps-1.3.1 /bin/bash < build
```

Rejoice that it prints four pairs of two identical checksums at the end.