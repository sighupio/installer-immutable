# SD Immutable Installer vTBD

Welcome to the release of version TBD of the Immutable installer for the [`SIGHUP Distribution`](https://github.com/sighupio/distribution) maintained by SIGHUP by ReeVo team.

## Package Versions 🚢

TBD

## Breaking Changes 💔

TBD

## Bug Fixes 🐛

- [[#56](https://github.com/sighupio/installer-immutable/pull/56)] haproxy: HAProxy now starts on a load balancer after an unclean stop, for example a power loss. Before this release, the old HAProxy container stayed on the node, and each start failed with `snapshot "haproxy": already exists`. The control-plane address then refused connections until you removed the container manually. The new systemd unit takes effect on the existing load balancers when you apply the cluster again, and HAProxy restarts one time.
- [[#58](https://github.com/sighupio/installer-immutable/pull/58)] os-upgrade: an upgrade now applies the new containerd configuration on nodes that do not reboot during the upgrade. Before this release, these nodes kept the old containerd settings until their next reboot. The installer now restarts containerd on them and waits for it, unless a staged system extension waits for a reboot.
- [[#60](https://github.com/sighupio/installer-immutable/pull/60)] containerd: the installer now checks that containerd can load a new configuration, including the files in `/etc/containerd/conf.d`, before writing it. Before this release, an invalid file in `conf.d` made containerd fail at the restart and the node became `NotReady`. Now the run stops with the containerd error, and `config.toml` and the running containerd are not changed.
- [[#67](https://github.com/sighupio/installer-immutable/pull/67)] kube-control-plane: an upgrade now restarts the kubelet of the control plane nodes, and drains the node first when the Kubernetes version changes. Before this release, when the upgrade did not reboot these nodes, they kept the old kubelet until their next reboot. If a node still has an old kubelet from an earlier upgrade, run `sudo systemctl restart kubelet` on it before you upgrade. The check after the upgrade now also fails when the running kubelet has another version. The role no longer writes a second copy of the kubelet patch.

## New features 🌟

TBD
