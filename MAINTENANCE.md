# SD Immutable Installer Maintenance Guide

## Versioning

The installer's versioning is **NOT** Semantic Versioning. The version of the installer is `v<maximum version of Kubernetes supported/tested>`. If a release includes fixes to the roles, bumps dependencies, etc. but it does NOT change the maximum supported version of Kubernetes, add the `-rev.X` suffix. For example, if the installer supports Kubernetes `v1.35.5` as maximum, a release of the installer must be `v1.35.5`, and a second release of the installer that does not change the maximum Kubernetes version is released, it should have the `v1.35.5-rev.1` version.

## Preparing a new release

Prepare the release in a pull request to `main` before you tag it. For examples, see [#29](https://github.com/sighupio/installer-immutable/pull/29) (new Kubernetes versions) and [#52](https://github.com/sighupio/installer-immutable/pull/52) (a `-rev.X` release).

### The `immutable.yaml` file

`immutable.yaml` pins the packages and the operating system for each Kubernetes version of the installer. furyctl reads only the entry of the Kubernetes version that the SD release sets in `kubernetes.immutable.version` of its `kfd.yaml`. furyctl gives the values of this entry to the Ansible roles as variables.

Each entry under `kubernetes.<version>` has these fields:

| Field                        | What it sets                                                                                                                                                                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `imageRegistry`              | The registry of the control plane images that kubeadm pulls, and of the `kubelet-csr-approver` image.                                                                                                                                     |
| `sandboxTag`                 | The tag of the `pause` image, which containerd uses as the sandbox image.                                                                                                                                                                 |
| `corednsImagePrefix`         | The path of the CoreDNS image in `imageRegistry`.                                                                                                                                                                                         |
| `haproxyImage`, `haproxyTag` | The HAProxy container of the load balancers.                                                                                                                                                                                              |
| `kubeletCsrApproverTag`      | The tag of the `kubelet-csr-approver` image.                                                                                                                                                                                              |
| `sysext`                     | The system extensions of the nodes: `containerd`, `kubernetes`, `etcd`, `keepalived`, `kubeadm` and `flatcar-python`. Each item has a `version`, and the `url` and `sha256` of the `.raw` file for each architecture (`x86-64`, `arm64`). |
| `flatcar`                    | The Flatcar `version` and `channel`. For each architecture, the files to boot (`kernel`, `initrd`), to install (`image`, `signature`) and to upgrade (`update`) a node, each with a `filename`, a `url` and a `sha256`.                   |

- The `version` of `flatcar-python` is the same as `flatcar.version`.
- The `version_major_minor` of the `kubernetes` sysext is `v<major>.<minor>` of the Kubernetes version.
- The images come from `registry.sighup.io/fury/on-premises`. Only the tags in `modules/on-premises/images.yml` of [container-image-sync](https://github.com/sighupio/container-image-sync) exist in this registry.

### What to update

1. If the release changes the version of a sysext, make sure that the release of this version exists in [installer-immutable-sysext](https://github.com/sighupio/installer-immutable-sysext/releases). Its CI builds the versions of `release_build_versions.txt` each Monday. You can also start the workflow manually.
2. If the release changes the Flatcar version, use the latest release of the `stable` channel. Mirror it to the SIGHUP release hosts with `scripts/mirror-flatcar.sh`. The script needs the S3 credentials of the release buckets (see `scripts/mirror-flatcar.sh -h`):

   ```sh
   scripts/mirror-flatcar.sh 4757.2.3
   ```

   The script makes sure that each file agrees with the Flatcar signing key or checksum. It writes the `flatcar` block and the `flatcar-python` item to `immutable-<flatcar version>.yaml`. In each entry that moves to this Flatcar version, replace the `flatcar` block and the `flatcar-python` item with them.
3. If the release adds a Kubernetes version, copy the entry of the previous patch version. Change the key of the copy to the new version, because `bump-sysext` changes only the items that exist. Then:
   - Set the `kubernetes` and `kubeadm` sysexts to the new version with `mise run bump-sysext` (see [Bumping a system extension](#bumping-a-system-extension)). If the minor version changes, also change `version_major_minor`.
   - Set `sandboxTag` to the `PauseVersion` of [`cmd/kubeadm/app/constants/constants.go`](https://github.com/kubernetes/kubernetes/blob/master/cmd/kubeadm/app/constants/constants.go) at the tag of the new Kubernetes version.
4. If the release changes another sysext, run `mise run bump-sysext` (see [Bumping a system extension](#bumping-a-system-extension)).
5. If the release adds a Kubernetes version or changes an image tag, make sure that container-image-sync has the new tags. These are the tags of the control plane, CoreDNS, `pause`, HAProxy and `kubelet-csr-approver` images. If a tag is missing, add it and run the sync before the release.
6. Remove the entries that no maintained SD release line uses (see [Removing a Kubernetes version](#removing-a-kubernetes-version)).
7. Move the entries of `docs/releases/unreleased.md` into `docs/releases/<version>.md`. Keep only the changes that users of the last final release can see. Then set `unreleased.md` back to the empty template.
8. In `docs/releases/<version>.md`, update the package table of each Kubernetes version.
9. In `docs/COMPATIBILITY_MATRIX.md`, add a row for the new installer version. Add a column for each new Kubernetes version.
10. Open the pull request. The `check-sysexts-and-flatcar-for-registry` step downloads each new file of `immutable.yaml` and compares it with its `sha256` (see [OCI artifacts](#oci-artifacts)). Make sure that this step passes.

## Releasing a new version

New releases are performed via CI pipelines. To trigger a new release:

1. Make sure that you have the `/docs/releases/<version>.md` file ready with the release notes (IMPORTANT: this file is not a changelog, but releases notes in human readable format with just the relevant information for the users).
2. Make sure that CI linting and tests are green on `main`.
3. Tag a release candidate if needed, using the tag format `v<version>-rc.<rc numnber>` (for example, `v1.35.5-rc.0`). For a revision, use `v<version>-rev.<X>-rc.<rc number>` (for example, `v1.36.5-rev.1-rc.0`). The release candidate uses the release notes of `v<version>-rev.<X>.md`.
4. Tag the release with `v<version>` (for example, `v1.35.5`) to trigger the release.

Each tag, also a release candidate, publishes the installer and its files to `registry.sighup.io/sd/` (see [OCI artifacts](#oci-artifacts)).

## Bumping a system extension

To change the version of a system extension (for example etcd or containerd) for one or more Kubernetes versions, use the `bump-sysext` task. It reads the checksums from the `SHA256SUMS` file of the [installer-immutable-sysext](https://github.com/sighupio/installer-immutable-sysext/releases) release and updates the URLs and checksums in `immutable.yaml`:

```sh
mise run bump-sysext -n docs/releases/v1.36.5.md etcd v3.6.15 1.35.9 1.36.5
```

The `-n` option is optional. It also updates the package tables of the release notes. Update the other text of the release notes yourself.

## Removing a Kubernetes version

furyctl reads only one entry of `immutable.yaml`: the Kubernetes version that the SD release sets in `kubernetes.immutable.version` of its `kfd.yaml`. Users cannot select a different Kubernetes version, so an entry that no SD release uses has no effect.

When no maintained SD release line uses a Kubernetes version, remove its entry from `immutable.yaml`. The release pipeline pushes all the files of `immutable.yaml` to `registry.sighup.io/sd/` (see [OCI artifacts](#oci-artifacts)), and each Flatcar version adds about 3 GB.

To find the Kubernetes version and the installer of an SD release, read its `kfd.yaml`:

```sh
git -C distribution show v1.36.0:kfd.yaml | yq '.kubernetes.immutable'
```

The tags of the installer keep their full `immutable.yaml`. To read the pins of an older release:

```sh
git show v1.36.5:immutable.yaml
```

## OCI artifacts

The CI publishes the installer and the files that `immutable.yaml` pins as OCI artifacts on `registry.sighup.io/sd/`. The steps use the [`sd-oci-push-plugin`](https://github.com/sighupio/generic-container-images/tree/master/sd-oci-push-plugin) Drone plugin.

| Step                                      | When                       | What it does                                                                                                                                                  |
| ----------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `check-sysexts-and-flatcar-for-registry`  | QA, on pull requests only  | Compares the pins of `immutable.yaml` with the registry. Downloads the files that are not in the registry and checks their `sha256`. It does not log in and does not push. |
| `publish-sysexts-and-flatcar-to-registry` | Release, on each tag       | Pushes each sysext as `sd/sysext/<name>:<version>`, and each Flatcar version as `sd/flatcar/boot:<version>` (kernel, initrd, image and image signature) and `sd/flatcar/update:<version>`. |
| `publish-installer-to-registry`           | Release, on each tag       | Pushes the git tree of the tag as `sd/installers/immutable:<tag>`. It runs after the files and after the GitHub release, so no published installer points to a missing file. |

The tags in `sd/` are immutable: nobody can change or delete them. A tag that already has all the files is skipped, so you can run a failed pipeline again. A tag that has different files fails the step.

- If a step fails with `exists with other files`, a sysext or Flatcar file changed but its version did not. Do not change the `sha256` of a version that is already in the registry. Build the sysext again with a new version, and pin the new version.
- A release candidate also publishes. Its installer tag, for example `sd/installers/immutable:v1.36.5-rev.1-rc.0`, stays in the registry.
- The robot account of the registry is in the Drone organization secrets `sd_registry_username` and `sd_registry_password`. Pull requests do not get these secrets, so the check step reads the registry without a login.

To run the check step on your computer, run this command from the root of the repository. The image is for `linux/amd64` only, so a computer with an ARM processor runs it in emulation:

```sh
docker run --rm --platform linux/amd64 -v "$PWD:/src" -w /src -e PLUGIN_MODE=sync -e PLUGIN_DRY_RUN=true quay.io/sighup/sd-oci-push-plugin:1.4.0_4.53.6
```

## Lint & format

> [!NOTE]
> Linting tasks are executed automatically in CI on every push.

The repository pins its lint and format tool chain through [`mise`](https://mise.jdx.dev/):

```sh
mise install
```

This installs all the needed tools (and their dependencies) in your machine.

Tasks live under `[tasks]` in `mise.toml` (no `Makefile`). Configuration is in `.yamlfmt`, `.yamllint`, and `.ansible-lint` at the repo root.

| Task                   | What it does                                                                 |
| ---------------------- | ---------------------------------------------------------------------------- |
| `mise run fmt`         | Rewrite YAML files in place with `yamlfmt`.                                  |
| `mise run fmt-check`   | Check YAML formatting without writing; exits non-zero if changes are needed. |
| `mise run lint`        | Run `yamllint` and `ansible-lint --profile production --strict`.             |
| `mise run lint-prod`   | Alias of `mise run lint` (the `production` profile is the default).          |
| `mise run docs`        | Generate the variable reference of every role README (see below).            |
| `mise run docs-check`  | Check that every role README is up to date; writes nothing.                  |
| `mise run test:download-retries` | Check that every `get_url` task of the roles has a retry (see `tests/download-retries/README.md`). |

> Note: `mise run lint` runs `ansible-lint` with `profile: production` and `strict: true` by default — there is no looser local profile. Findings against this profile are tracked as follow-up work and are not gated by this section. Run `mise run fmt-check && mise run fmt` to clean YAML formatting drift before sending a PR.

If the system already has a broken `/usr/bin/ansible-lint`, prefer `mise exec -- ansible-lint ...` or activate `mise` in your shell so the pinned version wins on `PATH`.

## Role documentation

The `README.md` of every role has two parts:

- a hand-written part for the users of the installer: a level-1 heading with the role name, an introduction that says
  what the role does and when furyctl runs it, a `## Requirements` section, and any other section the role needs;
- the variable reference, which [ansible-docsmith](https://github.com/foundata/ansible-docsmith) generates from the
  `meta/argument_specs.yml` of the role with the template `docs/templates/role-readme.md.j2`.

The variable reference is the text between these two markers:

```markdown
<!-- ANSIBLE DOCSMITH MAIN START -->
<!-- ANSIBLE DOCSMITH MAIN END -->
```

That text is generated: never edit it by hand, because the next generation overwrites it and `mise run docs-check` fails
until then. To change it, change the argument spec (or the template) and generate again. Everything outside the markers is
written by hand and is never touched by the generator.

Run `mise run docs` after changing an argument spec, and commit the READMEs it updates. It rewrites only the text between
the markers of `roles/*/README.md`; it does not touch the `defaults/` files.

```sh
mise run docs
```

Run `mise run docs-check` before sending a pull request; CI runs it too, in the `docs-check` step of the QA pipeline. It
changes no file and fails when a README is not up to date or has no markers, when a variable of a `defaults/` file is
missing from the argument spec, when a `default` of the argument spec differs from the `defaults/` file, when a role
README breaks the Markdown rules of `.markdownlint.yaml`, or when a role README still has the placeholder text (`FIXME`)
of a README that the generator created.

```sh
mise run docs-check
```

### Writing the argument specs

- Write every `short_description` and `description` for someone who operates a cluster with furyctl and has never opened
  this repository: say what the variable controls and what its value changes. Mark code, values and option names with
  Ansible markup, `C(...)`, `V(...)` and `O(...)`; the generator turns them into Markdown. Write a placeholder between
  angle brackets inside `C(...)`, so that it is not taken for HTML.
- A description can be a list of paragraphs. The table of the README shows the first paragraph; the other paragraphs,
  the choices, a default that spans several lines and nested options go to a details block after the table.
- In the `main` entry point, give every variable whose value in `defaults/main.yml` (`defaults/main.yaml` in the `sysctl`
  role) is a literal a `default` with the same literal value. `mise run docs-check` fails when the two differ.
- Never give a templated default, a value that contains `{{`, as `default` in an argument spec: Ansible resolves it when the
  role starts, and the play can fail. Leave the `default` out and describe the default in words, for example "Defaults to
  the fully qualified domain name of the node.".
- Entry points named after a task file, such as `preflight.yml`, cannot have a `default` either: the generator looks for a
  `defaults/<entry point>.yml` file that does not exist. The README of these roles links to `defaults/main.yml` instead.

### Documenting a new role

1. Write `meta/argument_specs.yml`, with a description for the role, for every entry point and for every variable, and the
   literal defaults of the `main` entry point.
2. Write `README.md` with the hand-written part and the two markers, with nothing between them. Without a README, the
   generator creates one with placeholder text that must be replaced.
3. Run `mise run docs`, then `mise run docs-check`.
4. Add the role to the table of roles of the repository `README.md`.
