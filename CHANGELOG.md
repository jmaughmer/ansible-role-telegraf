# Changelog

## Unreleased

### Added

- Initial release.
- Installs telegraf from the InfluxData repository on EL 9/10, with GPG-checked
  metadata, an optional exact-version pin verified against the repository
  before anything changes, and extra packages from the host repositories.
- Renders `/etc/telegraf/telegraf.conf` (the `[agent]` table and
  `[global_tags]`) and one drop-in per plugin entry into
  `/etc/telegraf/telegraf.d`, from the `telegraf_inputs`, `telegraf_outputs`,
  `telegraf_processors` and `telegraf_aggregators` variables. The TOML emitter
  handles scalars, arrays, sub-tables and arrays of tables, and always renders
  sub-tables after the scalars, so option order never matters.
- `telegraf_purge_dropins` removes drop-ins the role did not render, so the
  directory holds exactly what the variables describe.
- Restart handler on configuration change; configuration tasks are
  `no_log`-capable because drop-ins can hold credentials.
- Preflight validates the platform, drop-in name uniqueness, plugin-name
  patterns and option-value shapes; `meta/argument_specs.yml` documents every
  variable.
- Molecule lab scenario on the Proxmox test lab: EL9 + EL10, converge
  exercising the full configuration model, verify asserting the rendered TOML,
  the purge, ownership and metrics flowing through the pipeline.