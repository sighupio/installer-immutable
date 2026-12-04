# SD Immutable Installer vTBD

Welcome to the release of version TBD of the Immutable installer for the [`SIGHUP Distribution`](https://github.com/sighupio/distribution) maintained by SIGHUP by ReeVo team.

## Package Versions 🚢

TBD

## Breaking Changes 💔

TBD

## Bug Fixes 🐛

- [[#56](https://github.com/sighupio/installer-immutable/pull/56)] haproxy: HAProxy now starts on a load balancer after an unclean stop, for example a power loss. Before this release, the old HAProxy container stayed on the node, and each start failed with `snapshot "haproxy": already exists`. The control-plane address then refused connections until you removed the container manually. The new systemd unit takes effect on the existing load balancers when you apply the cluster again, and HAProxy restarts one time.
- [[#58](https://github.com/sighupio/installer-immutable/pull/58)] os-upgrade: an upgrade now applies the new containerd configuration on nodes that do not reboot during the upgrade. Before this release, these nodes kept the old containerd settings until their next reboot. The installer now restarts containerd on them and waits for it, unless a staged system extension waits for a reboot.

## New features 🌟

TBD
