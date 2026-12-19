# ansible-role-telegraf

An Ansible role that installs and configures Telegraf, the InfluxData metrics agent, on RHEL, AlmaLinux and Rocky Linux 9 and 10.

What it does:

- Installs telegraf from InfluxData's own repository — telegraf is not in the base Enterprise Linux repositories — with GPG-checked metadata, and an optional exact-version pin that is checked against the repository before anything changes.
- Renders `/etc/telegraf/telegraf.conf` — the `[agent]` table and `[global_tags]` — and one drop-in file per plugin under `/etc/telegraf/telegraf.d`, from structured variables. Drop-ins are the telegraf package's own convention: the packaged unit loads every `*.conf` in that directory on every start.
- Restarts telegraf when its configuration changes.
- Removes drop-ins the role did not render, so the configuration directory holds exactly what the variables describe.
- Hides the configuration tasks' output, because drop-ins can hold credentials.

## Requirements

- **Control node:** ansible-core 2.15 or later. The role uses `ansible.builtin` modules only — no collections.
- **Target hosts:** RHEL, AlmaLinux or Rocky Linux 9 or 10 (see [Supported platforms](#supported-platforms)), reachable over SSH, with access to `repos.influxdata.com` (or a mirror of it).

## Supported platforms

| Distribution | Versions | Tested |
|---|---|---|
| RHEL | 9, 10 | via the AlmaLinux builds below |
| AlmaLinux | 9, 10 | yes — the [molecule scenario](#testing) |
| Rocky Linux | 9, 10 | not tested |
| Other EL rebuilds | — | add to `telegraf_supported_distributions`; untested |
| Ubuntu | — | the deb path is not implemented; the role is EL-only |

The preflight asserts the `RedHat` os family, a distribution in
`telegraf_supported_distributions`, and a major version in 9 or 10.

## Installation

```bash
ansible-galaxy install jmaughmer.telegraf
```

or in a `requirements.yml`:

```yaml
roles:
  - name: telegraf
    src: https://github.com/jmaughmer/ansible-role-telegraf.git
    scm: git
    version: main
```

## Package source

Telegraf comes from InfluxData's repository. The role manages it unless told
otherwise:

- `telegraf_manage_repo: true` (default) imports the GPG key
  (`telegraf_repo_gpgkey`) and writes `/etc/yum.repos.d/influxdata.repo` with
  `telegraf_repo_baseurl` — the InfluxData repository for the host's release
  and architecture. Set it false when the repository is managed elsewhere (a
  mirror, a Satellite content view); the packages then come from whatever
  repositories are enabled on the host.
- `telegraf_repo_enabled: true` (default) keeps the repository available to
  routine `dnf update`. Set it false and pin `telegraf_version` when only this
  role should change the package: the pinned install still finds the version,
  because the role enables its repository for its own dnf tasks.
- `telegraf_version: ""` (default) installs the newest version the package
  source offers. Set it to an exact release (e.g. `1.40.4`) to pin: the role
  checks the version exists in the package source before changing anything, and
  fails with the available versions if it does not.
- `telegraf_extra_packages: []` installs additional OS packages from the
  host's enabled repositories.

## Quick start

```yaml
# group_vars/telegraf.yml
telegraf_global_tags:
  environment: production

telegraf_inputs:
  - name: cpu
    options:
      percpu: true
      totalcpu: true
  - name: mem
  - name: disk
  - name: swap
  - name: system

telegraf_outputs:
  - name: file
    options:
      files: ["stdout"]
```

```yaml
# playbook.yml
- hosts: telegraf
  become: true
  roles:
    - role: telegraf
```

[`examples/`](examples/) holds a working inventory and playbook:

```bash
cd examples
ansible-galaxy install -r requirements.yml
ansible-playbook playbook.yml
```

## Configuration model

The role owns two things:

1. **`/etc/telegraf/telegraf.conf`** — the `[agent]` table (collection and
   flush intervals, jitter, batch sizes, hostname, logging) and the
   `[global_tags]` table, from the `telegraf_agent_*` and
   `telegraf_global_tags` variables. The packaged telegraf.conf is replaced;
   the role owns this file.
2. **`/etc/telegraf/telegraf.d/*.conf`** — one drop-in per plugin entry in
   `telegraf_inputs`, `telegraf_outputs`, `telegraf_processors` and
   `telegraf_aggregators`. The packaged telegraf unit runs
   `telegraf -config /etc/telegraf/telegraf.conf --config-directory
   /etc/telegraf/telegraf.d`, so every `*.conf` in that directory is loaded on
   every start — the drop-in split is telegraf's own idiom, not a role
   invention.

### Plugin entries

Each entry in the four plugin lists is a mapping:

| Key | Meaning |
|---|---|
| `name` | the plugin, e.g. `cpu` — becomes `[[inputs.cpu]]`. Lower-case letters, digits and underscores. |
| `file` | optional drop-in file name, without `.conf`; defaults to `name`. Use it to give two instances of one plugin distinct files. |
| `options` | plugin options — see the rendering rules below. |

Entries accept only these three keys — the preflight fails on any other key,
because the renderer would silently drop what it does not know.

The role renders the TOML for you (ansible-core has no TOML filter), with one
rule worth knowing: **sub-tables always render after the scalars**, so the
option order in the variable never matters:

```yaml
telegraf_inputs:
  # scalars and arrays
  - name: cpu
    options:
      percpu: true
      totalcpu: true
      fieldexclude: ["usage_guest*"]
      # a mapping renders as a sub-table: [inputs.cpu.tagdrop]
      tagdrop:
        cpu: ["cpu6"]
  # two instances of one plugin need distinct file names
  - name: disk
    file: disk-inodes
    options:
      fieldinclude: ["inodes*"]

telegraf_outputs:
  - name: file
    options:
      files: ["stdout"]

telegraf_processors:
  # a list of mappings renders as an array of tables:
  # [[processors.rename.replace]]
  - name: rename
    options:
      replace:
        - tag: path
          dest: resource

telegraf_aggregators:
  - name: minmax
    options:
      period: "30s"
```

An option value must be a scalar, a list of scalars, a mapping, or a list of
mappings; the preflight rejects anything else (a list mixing the two, for
instance, or a null).

### Purge, ownership, secrets

- `telegraf_purge_dropins: true` (default) removes `*.conf` files in
  telegraf.d the role did not render — hand-written drop-ins included. Set it
  false to keep them. Drop-ins are flat: the role renders one file per entry
  directly in telegraf.d.
- The rendered files are `root:telegraf` mode `0640`
  (`telegraf_config_owner`/`_group`/`_mode`): drop-ins can hold credentials,
  and telegraf runs as its own user, which the group can read. Keep the mode
  group- or world-readable.
- `telegraf_no_log: true` (default) hides the output of the configuration
  tasks, so credentials do not surface in a verbose run.
- Telegraf expands `${VARIABLE}` in its configuration from its environment;
  the packaged unit reads `/etc/default/telegraf` when present, for secrets
  that should not live in the drop-ins at all.

## Variables

[`defaults/main.yml`](defaults/main.yml) documents every variable; the same
information is machine-readable in
[`meta/argument_specs.yml`](meta/argument_specs.yml) and shown by
`ansible-doc -t role ansible-role-telegraf`. The preflight
(`tasks/assert.yml`) keeps the semantic checks argument specs cannot express:
drop-in name uniqueness, plugin-name patterns, entry key sets, option-value
shapes, and string-valued global tags.

## Testing

[`molecule/default/`](molecule/default/) runs the role against two real KVM
VMs cloned from the Proxmox test lab's fleet onto its isolated labnet network:
`telegraf-default-el9` and `telegraf-default-el10` — the role's EL matrix,
with SELinux enforcing, the paths containers never could.
[`prepare.yml`](molecule/default/prepare.yml) gets the VMs onto the lab
resolver and lays down an unmanaged drop-in for the purge to remove. The
sequence is destroy → syntax → create → prepare → converge → idempotence →
check → verify → destroy. Converge configures global tags, five input entries
(including a sub-table and two instances of one plugin via `file:`), a stdout
output, a processor with an array of tables and an aggregator;
[`verify.yml`](molecule/default/verify.yml) asserts the rendered files hold
the expected TOML with the expected ownership, that the purge removed the
unmanaged drop-in, and that metrics flow through the configured pipeline —
journald captures the stdout output, and the verify checks the global tags
landed, the excluded fields are gone and the renamed tag is there.

Tests run on the lab's molecule control machine: `molecule`,
`molecule-proxmox` and the linters are preinstalled there, and the driver's
connection secrets and SSH key live only in its own config files. Nothing
lab-specific is in this repo beyond the fleet template names, the inline
`${LAB_NODE:-galactica}` and `${LAB_STORAGE:-galactica-fast}` fallback
defaults, and the VMID band 9370–9371; hosts, tokens and subnets never leave
the control machine. For several runs of this repo at once, use the lab's
`mlab` wrapper, which claims a free VMID band per run:

```bash
cd /root/lab/ansible-role-telegraf
/root/labnet/mlab                       # parallel-safe, recommended
molecule test                           # pinned band 9370-9371
```

The `LAB_*` environment variables override every lab fact without touching
the repo: `LAB_TEMPLATE_EL9` / `LAB_TEMPLATE_EL10` (each box's fleet
template), `LAB_VMID_0` / `LAB_VMID_1` (the band), `LAB_NODE`, `LAB_POOL`,
`LAB_STORAGE`, `LAB_SSH_USER`, `LAB_SSH_KEY`, `LAB_TIMEOUT`. The Test Lab
project's `molecule-labnet/` directory documents the lab itself, including the
VMID band map.

Not covered by the scenario: the Ubuntu deb path (the role is EL-only), EL8
(the role supports 9 and 10), the `telegraf_version` pin and its availability
check (the scenario installs the newest version), `telegraf_repo_enabled:
false`, `telegraf_purge_dropins: false`, and the non-default configuration
paths and service states (the scenario exercises the defaults).

## Role layout

```
├── defaults/main.yml
├── vars/main.yml
├── meta/
│   ├── main.yml
│   └── argument_specs.yml
├── tasks/
│   ├── main.yml
│   ├── assert.yml               # platform and variable validation
│   ├── repository.yml           # InfluxData GPG key + repo file
│   ├── install.yml              # package, with the version-availability check
│   ├── package_version_check.yml
│   ├── configure.yml            # telegraf.conf, drop-ins, purge
│   └── service.yml
├── handlers/main.yml            # restart telegraf on configuration change
├── templates/
│   ├── _macros.j2               # the TOML emitter
│   ├── telegraf.conf.j2         # [agent] + [global_tags]
│   └── plugin-dropin.conf.j2    # one plugin instance per file
├── examples/
└── molecule/                    # default — the Proxmox test-lab scenario
```

## Related roles

- [ansible-role-influxdb](https://github.com/jmaughmer/ansible-role-influxdb) and
  [ansible-role-grafana](https://github.com/jmaughmer/ansible-role-grafana):
  the rest of the InfluxData stack, from the same repository family.

## License

MIT. See [LICENSE](LICENSE).