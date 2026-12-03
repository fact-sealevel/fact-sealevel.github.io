# Tutorial 2: Making a `gopher-buckets` entry in the FACTS-module-registry

This tutorial demonstrates how to write an entry in the [facts-module-registry](https://github.com/fact-sealevel/facts-module-registry) for a new module (If you're not familiar with the module registry, we recommend checking out the FACT-sealevel Overview [page](../fact_sealevel_overview/index.md)). We'll continue with the example module we used in the previous [tutorial](build_facts_module_tutorial.md) and write an entry to add the gopher-buckets module to the FACTS-module-registry.

An entry in the module registry consists of a directory containing a single YAML file. The YAML file functions as a 'calling card' of the module, and includes the versioned container image holding the module software, information about input files and arguments, any files written by the module, and how it interacts with other modules in the FACTS2 ecosystem. 

## Prerequisites
Before writing a module YAML, your module should satisfy all of the conditions listed in the checkpoint after [Step 3](index.md#step-3-build-your-module) of the module contributor guide. 
 

## 1. Clone facts-module-registry repo
We want to make an addition to the [FACTS-module-registry](https://github.com/fact-sealevel/facts-module-registry). To do that we'll clone the repo, add our work on a feature branch and then open a PR in FACTS-module-registry.

Clone the repo:
```
git clone git@github.com:fact-sealevel/facts-module-registry.git
```
Create a new branch for this work:
![fmr_git_branch](../assets/images/fmr_branch_screenshot.png)

## 2. Create an entry for the module
Once you've cloned the FACTS-module-registry repository and moved to a feature branch, create a new directory for the module in the repo root next to the directories for other FACTS modules. Name it after your module's `module_name`, in kebab-case: here, `gopher-buckets`.

<figure markdown="span">
![fmr_directories](../assets/images/fmr_dirs.png)
<figcaption> Screen shot of directories for each module in FACTS-module-registry</figcaption>
</figure>

## 3. Create an empty module YAML file
In the `gopher-buckets` directory, we'll create the actual entry, a yaml file called `gopher_buckets_module.yaml`. The file is named after the module in snake_case, followed by `_module.yaml`. This is where we will fill in all of the information about our module. It is important that the module YAML adheres to a specific structure. For examples, you can see any of the entries already in the module registry. 

You can use the empty module yaml available [here](../fact_sealevel_overview/fmr/empty_module_yaml.md). Copy & paste this outline into the file just created. 

## 4. Complete module YAML file

Starting with the empty module YAML, fill in information about `gopher-buckets`.

### Preamble
Replace placeholders with our module name so that the top of the module YAML looks like this:

![module_yaml_top](../assets/images/gopher_buckets_module_yaml_preamble.png)

For several archives, list one URL per line.

The keys at the top of the file describe the module as a whole:

- **`module_name`**: the module's name in kebab-case, the same as the directory name.
- **`container_image`**: the module's container image and release tag, `ghcr.io/<owner>/<module-name>:<version>`. It is important that you use the actual tagged version (ie. `ghcr.io/fact-sealevel/module-name:0.1.0` and not `ghcr.io/fact-sealevel/module-name:latest`) because this will change over time and therefore not reference a specific version of the module.
!!! warning
    We did not issue a first release of the gopher-buckets module in the last tutorial, so line 8 is not correct. To reference the container of tagged version of our module, it must have a release. See [module contributor guide, step 4](index.md#step-4-issue-a-release) for more detail.

- **`command`**: the subcommand FEB passes to the container. Use `"main"` if your CLI has a single command, as gopher-buckets does; `"main"` means FEB adds no subcommand. Modules that run several commands from one container give the subcommand's name; for example, `ipccar5-icesheets` uses `command: "icesheets"`.
- **`uses_climate_file`**: `true` if the module can read projections from the climate step of a FACTS experiment.
- **`climate_file_required`**: `true` if the module *requires* them. Both are `false` for climate modules themselves and for modules that don't use climate projections.
- **`input_dir_name`** (optional): only for modules with several commands that share one input data directory. See [Name the directory after your module](packaging_module_input_data.md#name-the-directory-after-your-module). For an example, see [ipccar5-glaciers](https://github.com/fact-sealevel/facts-module-registry/blob/b8d06e2e485f2c4dea2014c6670d50f0138500d0/ipccar5-glaciers/ipccar5_glaciers_module.yaml#L17) and [ipccar5-icesheets](https://github.com/fact-sealevel/facts-module-registry/blob/b8d06e2e485f2c4dea2014c6670d50f0138500d0/ipccar5-icesheets/ipccar5_icesheets_module.yaml#L17).

The `# Input data archive:` comment lists the Zenodo download URL for each of the module's input data archives. Replace the placeholder with your module's URL(s):  

```yaml
# Input data archive:
# https://zenodo.org/records/<record-id>/files/my_module_project_data.tgz
```

See [Publish the archive on Zenodo](build_facts_module_tutorial.md#publish-the-archive-on-zenodo) in the module-building tutorial for how to create a Zenodo record with your data. See an example of an existing module [here](https://github.com/fact-sealevel/facts-module-registry/blob/b8d06e2e485f2c4dea2014c6670d50f0138500d0/ipccar5-icesheets/ipccar5_icesheets_module.yaml#L7).

### Arguments section
In the arguments section, there is an entry for every flag that is passed to the module CLI. Entries are grouped into sections under `arguments`: `top_level`, `options`, `fingerprint_params`, `inputs`, and `outputs`. Every section is optional: include only the sections for the kinds of arguments your module has. You can read more about the different sections in the [About Module YAML Files](../fact_sealevel_overview/fmr/about_module_registry_entry.md) page.

Each entry must have at least the following fields:

```yaml
- name: "rng-seed"                     # the CLI flag without the leading --
  type: "int"                          # str | int | float | bool | file | dir
  source: "module_inputs.options.seed" # where FEB gets the value
```

`source` tells FEB where to read the value from when it creates and pre-populates an experiment config file:

- **`metadata.<key>`**: the value comes from experiment-wide settings passed to `feb setup-experiment`, such as `metadata.nsamps` or `metadata.scenario`.
- **`module_inputs.<section>.<key>`**: FEB adds `<key>` to your module's section of the experiment config, filled in from the entry's `default_value` or `filename`, and users can edit it there. You choose `<key>`; we recommend the snake_case form of `name`, for example `module_inputs.inputs.bucket_size_input_file` for `bucket-size-input-file`.

The random seed is the one exception: always use `source: "module_inputs.options.seed"`, whatever your flag is called.

#### What goes in each section

- **`top_level`**: experiment-wide values, usually with a `metadata.*` source: `pipeline-id`, `nsamps`, `scenario` (with `transform: "scenario_name"`), `baseyear`, `pyear-start`, `pyear-end`, `pyear-step`, and `location-file` (mounted from `/mnt/shared_in`). Include only the ones your CLI accepts. A climate module with only global output, for example, has no `location-file`.
- **`options`**: the module's own parameters, each with a `default_value`. For gopher-buckets, these are `rng-seed` and `coef-a` through `coef-n`.
- **`fingerprint_params`**: only if your module reads the shared fingerprint directory (`FPRINT`), mounted from `/mnt/shared_in`.
- **`inputs`**: one of three kinds:
    - **Module-specific data:** a `type: "file"` entry with `filename`, or a `type: "dir"` entry with `default_value`, giving the path relative to your module's data directory. It must match the path inside your input data archive (see [Paths must match your module YAML](packaging_module_input_data.md#paths-must-match-your-module-yaml)).
    - **The climate input**, for modules that read projections from the climate step: copy the block below, changing only `name`, `source`, and `help` to match your CLI. `climate_step_output` names the climate module's output argument (`output-climate-file` in [fair2-climate](https://github.com/fact-sealevel/facts-module-registry/blob/main/fair2-climate/fair2_climate_module.yaml)), and `external_volume: true` tells FEB the file comes from another module, not from input data.
    - **Other modules' outputs**, such as the totaled sea-level file an extreme sea-level module reads: mounted from the `output` volume at `/mnt/out`.
- **`outputs`**: the files your module writes, listed under `files:`. Each needs `filename`, `output_type` (`global` or `local`), and `pass_to_total`, and mounts the `output` volume at `/mnt/out` with `transform: "filename"`. If your module doesn't take output file flags, use `outputs: {}`.

For gopher-buckets, the `inputs` and `outputs` sections look like this:

```yaml
  inputs:
    - name: "climate-data-file"
      type: "file"
      source: "module_inputs.inputs.climate_data_file"
      help: "Climate projections from the climate step"
      climate_step_output: "output-climate-file"
      external_volume: true
      mount:
        volume: "output"
        container_path: "/mnt/out"
        transform: "filename"
    - name: "bucket-size-input-file"
      type: "file"
      source: "module_inputs.inputs.bucket_size_input_file"
      help: "Distribution of gopher bucket sizes"
      filename: "bucket_size.csv"
      mount:
        volume: "module_specific_input"
        container_path: "/mnt/module_specific_in"

  outputs:
    files:
      - name: "output-gslr-file"
        type: "file"
        source: "module_inputs.outputs.output_gslr_file"
        help: "Global mean sea-level change due to gophers"
        filename: "gslr.nc"
        output_type: "global"
        pass_to_total: true
        mount:
          volume: "output"
          container_path: "/mnt/out"
          transform: "filename"
```

#### Other fields

These are the fields most modules use. For every field, including less common ones such as `allowed_values`, `multiple`, and `envvar`, see the [field reference](../fact_sealevel_overview/fmr/about_module_registry_entry.md#argument-fields).

| Field | Used in | Meaning |
|---|---|---|
| `help` | any entry | A description of the argument. Write a real description, not a placeholder. |
| `optional` | any entry | Whether the module can run without this argument. Defaults to `false`. |
| `default_value` | `options`, `dir` inputs, `fingerprint_params` | The value FEB fills in for users. |
| `filename` | `file` inputs, outputs | The file name, or a path relative to the mounted directory. |
| `transform` | `top_level` entries, `mount` | `scenario_name` passes the scenario's name. `filename` passes only the file name, so don't use it on a module-specific input in a subdirectory (see the [warning](packaging_module_input_data.md#paths-must-match-your-module-yaml)). |
| `mount` | any entry that is a path | `container_path` and `volume`, both required. See [Volumes section](#volumes-section). |
| `output_type` | outputs | `global` or `local`. |
| `pass_to_total` | outputs | Whether the output is included when FACTS totals sea-level contributions. Defaults to `true`; set it explicitly. Set it to `false` for diagnostic files, such as quantiles, or regional/total files that would otherwise cause areas to be double-counted. |
| `climate_step_output` | the climate input | The `name` of the climate module's output argument that this input reads. |
| `external_volume` | the climate input | `true`: the file comes from another module's output. |

### Volumes section

The final section of the module YAML lists the directories FEB mounts into your container. Include only the volumes your module uses, and copy each one's `host_path` and `container_path` exactly:

```yaml
volumes:
  module_specific_input:
    host_path: "module_inputs.input_paths.module_specific_input_dir"
    container_path: "/mnt/module_specific_in"
    help: "Input data specific to gopher-buckets"
  shared_input:
    host_path: "module_inputs.input_paths.shared_input_dir"
    container_path: "/mnt/shared_in"
    help: "Input data shared across modules"
  output:
    host_path: "module_inputs.output_paths.output_dir"
    container_path: "/mnt/out"
    help: "Output directory"
```

Every `mount` in the arguments section needs a `container_path` that matches one of these volumes, and a `volume` set to that volume's key (for example, `volume: "module_specific_input"` for `/mnt/module_specific_in`). Some existing registry entries use other key names, such as `module_specific_in` or `input`. For new modules, use the names above.

## Open a Pull Request in FACTS-module-registry
Once you have completed the module YAML file, open a PR in the FACTS-module-registry repo. A maintainer will review it and either approve it or suggest changes before it can be merged into the main branch of the repo.

## Recap

In this tutorial, we used the FACTS module created in [tutorial 1](build_facts_module_tutorial.md), and learned how to submit an entry for this module to the FACTS module registry. 

The last step in submitting your module to the FACTS framework and making it accessible to future FACTS users is to add instructions to download your module's data so that it can be used alongside other modules in a FACTS experiment. This is covered in [tutorial 3: packaging module input data](packaging_module_input_data.md)