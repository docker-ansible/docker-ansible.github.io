# Docker Ansible Test

The Docker Ansible ecosystem uses dedicated repositories and in-repository
utilities to exercise images and the GitHub Action.

This page explains how the project is tested and how you can run quick smoke
tests before relying on an image in your own automation.

The current image-test release is `v2.7.6`. The action integration-test release
is `v1.1.1`. The current default-branch snapshot, verified on 2026-12-07, is:

| Project | `main` commit | Release/tag |
| --- | --- | --- |
| Docker Ansible | [`4cc29bc36d9a6c54f36f2e9ff38c0f964d5538cf`](https://github.com/willhallonline/docker-ansible/commit/4cc29bc36d9a6c54f36f2e9ff38c0f964d5538cf) | `v6.5.1` |
| Docker Ansible Test | [`36be23650eb774aa088c4477c7f2a111f937d374`](https://github.com/willhallonline/docker-ansible-test/commit/36be23650eb774aa088c4477c7f2a111f937d374) | `v2.7.6` |
| Docker Ansible GitHub Action | [`00ada4be6d3b409f940f52a3d500f4454cb351d4`](https://github.com/willhallonline/docker-ansible-github-action/commit/00ada4be6d3b409f940f52a3d500f4454cb351d4) | `v1.1.2` |
| Docker Ansible GitHub Action Test | [`eb77082b6dda50d70031d9211d9a95e4c27fff28`](https://github.com/willhallonline/docker-ansible-github-action-test/commit/eb77082b6dda50d70031d9211d9a95e4c27fff28) | `v1.1.1` |

## Test-related repositories

| Project | Repository | Purpose |
| --- | --- | --- |
| Docker Ansible Test | [`willhallonline/docker-ansible-test`](https://github.com/willhallonline/docker-ansible-test) | Exercises the published Docker Ansible images. |
| Docker Ansible GitHub Action Test | [`willhallonline/docker-ansible-github-action-test`](https://github.com/willhallonline/docker-ansible-github-action-test) | Exercises the Docker Ansible GitHub Action. |
| Test utilities | [`testing-utils/`](https://github.com/willhallonline/docker-ansible/tree/main/testing-utils) | Helpers kept in the core repository for image testing. |

!!! note "What these tests prove"
    The image-test workflow confirms that each matrix image builds and that
    `ansible-playbook --version` runs from the pushed digest. The action-test
    workflow runs a localhost playbook and checks the action's reported exit
    code. Neither workflow is a systemd or general playbook-integration test,
    and neither proves SSH, Vault, Galaxy, extra-vars, working-directory,
    host-key-checking, deployment-host behaviour, every Python dependency, or
    every target platform.

## What is exercised

The ecosystem tests focus on practical behaviours:

- the image can be pulled and started;
- supported Ansible and base-OS combinations build successfully;
- the published image digest runs `ansible-playbook --version`; and
- the GitHub Action can invoke a localhost playbook and report its exit code.

The `docker-ansible-test` systemd-image workflow currently tracks 25 explicit
active build-matrix entries and emits `latest` only for
`2.22-debian-trixie`. The active matrix covers Debian Bookworm and Bookworm
Slim (2.18 and 2.19), Debian Trixie and Trixie Slim (2.18 through 2.22),
Rocky Linux 10 (2.18 through 2.21), Ubuntu 24.04 (2.18 through 2.21), and
Ubuntu 26.04 (2.20 through 2.22). Alpine is intentionally excluded because
these images provide systemd, while Alpine uses OpenRC. Ubuntu 22.04 has a
repository Dockerfile but no active workflow entries. Retained 2.16 and 2.17
compatibility tags and older historical registry tags are not active support.
The current image-test set is 26 tags: the 25 matrix tags plus the `latest`
alias.

Successful push and scheduled builds publish to both
[`willhallonline/ansible-test`](https://hub.docker.com/r/willhallonline/ansible-test)
and
[`ghcr.io/willhallonline/docker-ansible-test`](https://github.com/willhallonline/docker-ansible-test/pkgs/container/docker-ansible-test);
pull requests build without publishing. The workflow runs once weekly on
Monday at 02:00 UTC, and also supports pushes to `main` and manual dispatch.
The `v2.7.6` release aligns the systemd test images with the current
2.18–2.22 core-image matrix and documents the repository's digest-based smoke
test. The latest successful repository workflow run is
[#46379606407](https://github.com/willhallonline/docker-ansible-test/actions/runs/46379606407)
from 2026-11-30 at the current `main` commit
[`36be23650eb774aa088c4477c7f2a111f937d374`](https://github.com/willhallonline/docker-ansible-test/commit/36be23650eb774aa088c4477c7f2a111f937d374).
It is a successful Dependabot update workflow run; the latest successful
Docker Ansible Test Matrix Build remains
[#45154020409](https://github.com/willhallonline/docker-ansible-test/actions/runs/45154020409)
from 2026-11-23.

After a published image is built, CI runs the exact GHCR image by its immutable
build digest with cgroup support, `/run` and `/run/lock` tmpfs mounts, and
`--user root`, then executes only `ansible-playbook --version`:

```bash
docker run --rm \
  --cgroupns=private \
  --user root \
  --tmpfs /run --tmpfs /run/lock \
  -v /sys/fs/cgroup:/sys/fs/cgroup:rw \
  ghcr.io/willhallonline/docker-ansible-test:2.22-debian-trixie@sha256:<build-digest> \
  ansible-playbook --version
```

This digest smoke test does not validate default systemd/PID 1 startup,
service-management behaviour, a localhost playbook, the default non-root
`ansible` user, or healthcheck behaviour. These systemd test images explicitly
run as `root`, so this smoke test does not represent the core image family's
default user. See the systemd usage guidance below when testing those
behaviours yourself. Current image-test builds publish
AMD64 and ARM64 except Ubuntu 24.04, which is AMD64-only; no ARMv7 variants
are built.

The action-test repository's
[workflow](https://github.com/willhallonline/docker-ansible-github-action-test/blob/main/.github/workflows/test.yml)
enumerates 65 image tags: three aliases (`latest`, `alpine`, and `ubuntu`) plus
62 versioned tags. The matrix includes 45 current Ansible 2.18–2.22 tags and
aliases plus 20 retained tags for legacy Ansible 2.16/2.17 lines. Ansible
2.9–2.15 are excluded, and the compatibility matrix is not the active core
support matrix. Use the core project's
[supported-tags table](https://github.com/willhallonline/docker-ansible#supported-tags-and-respective-dockerfile-links)
as the source of truth for published image support.
Its compatibility ranges are Alpine 3.21–3.24; Debian Bookworm and Bookworm
Slim through Ansible 2.19; Debian Trixie and Trixie Slim from 2.17 through
2.22; Rocky Linux 10 from 2.16 through 2.21; Ubuntu 22.04 for 2.16–2.17;
Ubuntu 24.04 for 2.16–2.21; and Ubuntu 26.04 for 2.20–2.22. These ranges
describe test coverage, not a promise that every retained tag is actively
maintained.
Each job pins `willhallonline/docker-ansible-github-action@v1.1.1`, runs a
localhost playbook smoke test, and asserts that the action's
`steps.ansible.outputs.exit-code` output is the string `0`.
This repository is an integration/smoke-test project, not a production
workflow example.
The workflow runs weekly on Monday at 06:00 UTC with up to 20 matrix jobs in
parallel and is also run on pushes, pull requests, and manual dispatch.

The matrix now includes the four upstream Ansible 2.22 compatibility tags:
Alpine 3.24, Debian Trixie, Debian Trixie Slim, and Ubuntu 26.04. The smoke test
does not prove SSH, Vault, Galaxy, extra-vars, working-directory,
host-key-checking, linting, failure paths, or architecture variants.

## Use the systemd test images

`willhallonline/ansible-test` starts systemd as PID 1 and needs a delegated
cgroup hierarchy. Start it in the background so commands can be run with
`docker exec`; a modern cgroup v2 host normally works without `--privileged`:

```bash
docker run -d --name ansible-test \
  --cgroupns=private \
  --tmpfs /run --tmpfs /run/lock \
  -v /sys/fs/cgroup:/sys/fs/cgroup:rw \
  willhallonline/ansible-test:2.22-debian-trixie

docker exec -it ansible-test /bin/bash
docker rm -f ansible-test
```

For role or playbook testing, add the project mount and run the selected image:

```bash
docker run -d --name ansible-test \
  --cgroupns=private \
  --tmpfs /run --tmpfs /run/lock \
  -v /sys/fs/cgroup:/sys/fs/cgroup:rw \
  -v "$PWD:/ansible" \
  willhallonline/ansible-test:2.22-debian-trixie

docker exec ansible-test ansible-playbook /ansible/playbook.yml
docker rm -f ansible-test
```

Prefer rootless Podman or the cgroup v2 configuration above. Use
`--privileged` only as a last resort on older CI hosts because it removes
important container isolation.

## Smoke-test an image

Start with the smallest possible command:

```bash
docker run --rm willhallonline/ansible:latest ansible --version
```

You should see Ansible version output, Python details, and configured module
search paths.

Test `ansible-lint` too:

```bash
docker run --rm willhallonline/ansible:latest ansible-lint --version
```

If both commands work, Docker can start the image and the main tools are present.

## Smoke-test a mounted project

Mount your current directory into `/ansible` and set it as the working directory:

```bash
docker run --rm   -v "$PWD:/ansible"   -w /ansible   willhallonline/ansible:latest   ansible --version
```

This confirms that Docker volume mounting works in your shell and that the
container can read your project files.

## Run a localhost playbook

Create a small playbook in your project:

```yaml
- name: Localhost smoke test
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Show the container runtime
      debug:
        msg: "Ansible is running inside the container"
```

Run it with a one-host inline inventory:

```bash
docker run --rm   -v "$PWD:/ansible"   -w /ansible   willhallonline/ansible:latest   ansible-playbook -i localhost, smoke.yml
```

!!! tip "Use `connection: local`"
    Without `connection: local`, Ansible may try to SSH to `localhost`. Inside a
    container that is usually not what you want for a local smoke test.

## Run a syntax check

For playbooks that should not make changes during a quick validation, run a
syntax check:

```bash
docker run --rm   -v "$PWD:/ansible"   -w /ansible   willhallonline/ansible:latest   ansible-playbook --syntax-check -i localhost, smoke.yml
```

## Run ansible-lint

If your project has Ansible content, run:

```bash
docker run --rm   -v "$PWD:/ansible"   -w /ansible   willhallonline/ansible:latest   ansible-lint
```

If you need a specific lint target:

```bash
docker run --rm   -v "$PWD:/ansible"   -w /ansible   willhallonline/ansible:latest   ansible-lint playbooks/site.yml
```

## Test a pinned tag

For CI and production, smoke-test the same tag you plan to use:

```bash
docker run --rm willhallonline/ansible:2.21.6-alpine-3.24 ansible --version
```

Replace the tag with the Ansible-version and base-OS combination you selected.

## Test with extra dependencies

Some playbooks require collections or Python packages. Prefer testing those in a
small derived image or a controlled CI step rather than mutating a long-lived
container manually.

```Dockerfile
FROM willhallonline/ansible:2.21.6-debian-trixie
USER root
RUN uv pip install --system --break-system-packages --no-cache example-package
USER ansible
```

!!! warning "Keep customisations repeatable"
    If an extra package is required for automation, encode it in a Dockerfile,
    requirements file, or CI step. Avoid undocumented manual container changes.

## Troubleshooting failed smoke tests

| Symptom | Next step |
| --- | --- |
| Image cannot be pulled | Check the tag and network access to Docker Hub. |
| `ansible` not found | Confirm you are using a `willhallonline/ansible` image tag. |
| Mounted files are missing | Check the `-v "$PWD:/ansible"` path and Docker Desktop file sharing settings. |
| Localhost playbook tries SSH | Add `connection: local` to the play. |
| Native Python dependency fails on Alpine | Try a Debian or Ubuntu image, or add Alpine build dependencies. |

## Related documentation

- [Docker Ansible](docker-ansible.md)
- [Docker Ansible GitHub Action](github-action.md)
- [Quick start](../getting-started/quick-start.md)
- [Troubleshooting](../reference/troubleshooting.md)
