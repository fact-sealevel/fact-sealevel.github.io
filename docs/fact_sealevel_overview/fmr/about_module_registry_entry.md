# About the FACTS-module-registry entry (module YAML file)
This page is a reference for the keys and fields a module YAML file can use. For a step-by-step walkthrough, see the [registry tutorial](../../module_contributor_docs/submit_module_to_fmr_tutorial.md). To start a new entry, copy the [empty module YAML](empty_module_yaml.md).

## Top-level keys

| Key | Type | Required | Notes |
|---|---|---|---|
| `module_name` | str | yes | Kebab-case; must equal the directory name |
| `container_image` | str | yes | Full image URI with a tag or digest (see below) |
| `arguments` | map | yes | See [Argument fields](#argument-fields) |
| `volumes` | map | yes | See [Volumes](#volumes) |
| `command` | str | usually | Subcommand FEB passes to the container before the flags. `"main"` means no subcommand (the image's default command) |
| `uses_climate_file` | bool | usually | `true` if the module can read climate-step output |
| `climate_file_required` | bool | usually | `true` if the module requires that climate file |
| `input_dir_name` | str | no | Shared input data directory for several entries; see [Name the directory after your module](../../module_contributor_docs/packaging_module_input_data.md#name-the-directory-after-your-module) |
| `depends_on` | list | no | Compose service dependencies |
| `skip_fingerprint_params` | bool | no | `true` makes FEB skip any `fingerprint_params` entries. Leaving the section out has the same effect |
| `per_workflow` | bool | no | `true` runs one service per workflow rather than per module (used by `facts-total`) |
| `output_types` | list | no | Defaults to `[global, local]` |

**Pinning the image.** Use either a semver tag (`my-module:0.1.0`) or a digest (`my-module@sha256:281e89...`, as `emulandice2-*` does). A digest is exactly reproducible; a tag is easier to read. Don't use `:latest`.

**Multi-command images.** If your container's entrypoint is a Click *group* with subcommands, each subcommand gets its own registry entry pointing at the same image. `ipccar5` does this: `ipccar5-glaciers` sets `command: "glaciers"` and `ipccar5-icesheets` sets `command: "icesheets"`, both on the same `ipccar5` image, and both set `input_dir_name: "ipccar5"`.

---

## Argument fields

Arguments are grouped into the subsections `top_level`, `options`, `fingerprint_params`, `inputs`, and `outputs` (with `files` and `other`). Every subsection is optional. Every entry needs `name` (the CLI flag without the leading `--`), `type` (`str`, `int`, `float`, `bool`, `file`, or `dir`), and `source` (where FEB reads the value).

| Field | Allowed in | Meaning |
|---|---|---|
| `name`, `type`, `source` | all | Required. FEB passes the value as `--{name}={value}`. The flag name doesn't have to match the source: `ipccar5-glaciers` maps `metadata.baseyear` onto `--start-year`. |
| `help` | all | Description of the argument. For `options`, this is the main documentation users see in their experiment config. |
| `optional` | all | Whether the module can run without this argument. Defaults to `false`. |
| `mount` | all | `container_path` and `volume` (both required) and an optional `transform`. See [Volumes](#volumes). |
| `transform` | `top_level`, `fingerprint_params`, `mount` | See [Transforms](#transforms). |
| `default_value` | `options`, `fingerprint_params`, `inputs` | The value FEB fills in for users. For a `dir` input, the directory's path relative to the module's data directory. |
| `filename` | `fingerprint_params`, `inputs` (string or list), `outputs.files` | File name, or path relative to the mounted directory. For module-specific inputs, it must match the path in the input data archive. |
| `filename_map` | `inputs`, `outputs.files` | Picks the filename based on option values. See [Less common fields](#less-common-fields). |
| `multiple` | `options`, `inputs` | `true` makes FEB pass the flag once per value. |
| `envvar` | `options`, `inputs` | Passes the value to the container as this environment variable instead of a flag. |
| `allowed_values` | `options` | List of accepted values. |
| `external_volume` | `inputs` | `true`: the file comes from another module's output, not from input data. Used on the climate input. |
| `climate_step_output` | `inputs` | On the climate input: the `name` of the climate module's output argument to read. See [`climate_step_output` values](#climate_step_output-values). |
| `output_type` | `outputs.files` (required) | See [`output_type` values](#output_type-values). |
| `pass_to_total` | `outputs.files` | Whether the file is fed into `facts-total`. Defaults to `true`. Set it to `false` for diagnostic files, such as quantiles, that would otherwise be double-counted. |

### `metadata` sources

`top_level` arguments usually read experiment-wide values from `metadata.*`. FEB collects these across all selected modules and asks for them once. Reuse these spellings so values are shared rather than duplicated:

| Source | Meaning |
|---|---|
| `metadata.pipeline-id` | Run identifier |
| `metadata.scenario` | Emissions scenario (use with `transform: "scenario_name"`) |
| `metadata.nsamps` | Sample count |
| `metadata.baseyear` | Reference/zeroing year |
| `metadata.pyear_start` / `_end` / `_step` | Projection year range |
| `metadata.location-file` | Localization site list |

Module-specific values use `module_inputs.<section>.<key>`. The random seed always uses `module_inputs.options.seed`, whatever the flag is called.

### `climate_step_output` values

The output `name`s declared by the climate modules. `fair-temperature` and `fair2-climate` both expose:

- `output-climate-file`
- `output-gsat-file`
- `output-oceantemp-file`
- `output-ohc-file`

### `output_type` values

| Value | Meaning |
|---|---|
| `global` | Global mean sea-level contribution |
| `local` | Localized sea level at the requested sites |
| `total` | Aggregated total across components |
| `esl` | Extreme sea level |

### Transforms

`transform` applies a named function to a value before it reaches the CLI. FEB implements two:

| Transform | Effect |
|---|---|
| `filename` | Passes only the file name, not the full path. Output mounts almost always use it. Don't use it on a module-specific input in a subdirectory, because the subdirectory would be dropped. |
| `scenario_name` | Extracts the scenario string from FEB's scenario object |

Adding a new transform isn't only a registry change: FEB dispatches on the transform name in `module_service_spec.py`. Open an issue if you need one, and the maintainers can help.

### Less common fields

**`allowed_values`:**

```yaml
  - name: "region"
    type: "str"
    source: "module_inputs.options.region"
    default_value: "ALL"
    allowed_values: ["ALL", "EAIS", "WAIS", "PEN"]
    help: "Region within this ice source to use."
```

**`filename_map`** picks the filename from option values. The single-key form maps one option's values to filenames. The multi-key form, used by `emulandice2-*`, nests several:

```yaml
    filename_map:
      keys: [pyear_end, region]
      map:
        2300:
          ALL: "emu_file/AIS_ALL_2300_260601_EMULATOR.RData"
          WAIS: "emu_file/AIS_WAIS_2300_260601_EMULATOR.RData"
        2100:
          ...
```

If no entry matches, FEB falls back to `filename`, or reports the valid values if there is no `filename`.

**`envvar`**, for values that must reach the container as environment variables (the `emulandice` R harness needs this):

```yaml
  - name: "forcing-head-path"
    type: "file"
    source: "module_inputs.inputs.forcing_head_path"
    envvar: "EMULANDICE_FORCING_HEAD_PATH"
```

**`outputs.other`**, for outputs that aren't single files, such as directories:

```yaml
  outputs:
    other:
      - name: "output-glacier-dir"
        type: "str"
        source: "module_inputs.outputs.output_glacier_dir"
        optional: true
        help: "Directory into which per-glacier GSLR files are written"
        mount:
          volume: "output"
          container_path: "/mnt/out"
```

---

## Volumes

The `volumes` section lists the directories FEB mounts into the container. Include only the volumes your module uses, with these `host_path` and `container_path` values:

| Key | `host_path` | `container_path` |
|---|---|---|
| `module_specific_input` | `module_inputs.input_paths.module_specific_input_dir` | `/mnt/module_specific_in` |
| `shared_input` | `module_inputs.input_paths.shared_input_dir` | `/mnt/shared_in` |
| `output` | `module_inputs.output_paths.output_dir` | `/mnt/out` |

Each volume can also have a `help` string.

- **FEB identifies the output volume by its `host_path`**, which must contain `output_paths`. That's how it detects inputs that come from other modules' outputs.
- **`container_path` appears in two places:** on the volume and on each argument's `mount`. Keep them consistent; a mismatch is the most common cause of a module that starts but can't find its files.
- **Set each `mount.volume` to the key of the matching volume.** Some existing entries use other names, such as `module_specific_in` or `input`; for new modules, use the keys above.
