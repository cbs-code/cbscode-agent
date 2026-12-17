# agent/packaging/

How the agent reaches a machine and stays correct there:

- `install.sh`, the install script you run as root, and the exact install command the panel shows;
- the systemd unit templates (the service, the firewall unit and timer, the root update helper);
- the tarball build: which files go into a release and how (pinned CPython and wheels);
- the release library: the manifest format, signing, and the verification the installer and the updater run;
- Docker mode: `compose.yaml`, the agent image, the root firewall loop and the update helper container.

Source: arrives with the first open-source release.
