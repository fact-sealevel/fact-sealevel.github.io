# Tutorial 3: Packaging module input data

This tutorial is for FACTS module contributors; here, you will see how to prepare instructions for future FACTS users to download the data necessary to run your module in FACTS experiments. It explains how to write the commands that download your module's data so that your module aligns with the [download instructions](../getting_started/downloading_input_data.md) FACTS2 users already follow for existing modules.

## Prerequisites  
Before completing these steps, you should have the following:  

- A working module CLI application that ingests set input data (ie. files do not need to be substituted or updated before the module is ready for use),  
- An [entry](module_requirements.md#5-an-entry-in-the-facts-module-registry) in the FACTS module registry,
- A published [Zenodo](https://zenodo.org) record (or equivalent) containing your module's input data as one or more `.tgz` archives. [Tutorial step 14](build_facts_module_tutorial.md#14-prepare-and-publish-your-modules-input-data) covers preparing the data and [publishing it](build_facts_module_tutorial.md#publish-the-archive-on-zenodo). These instructions use Zenodo as an example.

This page starts from your stand-alone module's data layout: the input directory your module reads from when you run it on its own (for example, `input/` or `data/` in your project root), filled from your Zenodo record.

## Overview
This page has three parts:

1. **[How FACTS-experiment-builder finds your data](#part-1-how-facts-finds-your-data):** How users get module data, and how your directory name and module YAML paths must line up with it.

2. **[Writing your download block](#part-2-writing-your-download-block):** [Check your Zenodo record](#check-your-zenodo-record), [compare it with your module YAML](#compare-your-data-with-your-module-yaml), then write your [download block](#the-download-block): the commands users copy to download your data.

3. **[Testing and submitting](#part-3-testing-and-submitting):** Set up a FACTS workspace and [test your download block](#test-your-download-block) the way a user would, then [open your pull requests](#open-your-pull-requests). The [final checklist](#final-checklist) at the end summarizes what reviewers look for in your data and pull requests.

!!! note
    The examples on this page use `feb` for short. If you run FEB with `uvx`, as in [Getting started](../getting_started/index.md#1-install-the-required-software), replace `feb` with `uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb`.

---

## Part 1: How FACTS-experiment-builder finds your data

New users starting to use FEB to configure FACTS experiments will complete the following steps: 

1. Create two directories, usually inside their workspace, and download the [shared input data](../getting_started/downloading_input_data.md#shared-input-data) into `shared_input_data/` (see [Getting started, step 4](../getting_started/index.md#4-download-input-data)):
   ```
   data/
   ├── module_specific_input_data/
   │   ├── fair-temperature/
   │   ├── larmip-ais/
   │   └── my-module/            <- your data goes here
   └── shared_input_data/
       ├── FPRINT/
       └── location.lst
   ```
2. For each module, users copy these commands from the module's section of the [module-specific input data](../getting_started/downloading_input_data.md#module-specific-input-data) list (for example, [larmip-ais](../getting_started/downloading_input_data.md#larmip-ais)). Each module's download block makes a subdirectory under `module_specific_input_data/`, runs `curl` for one or more `.tgz` archives from Zenodo into it and runs `tar -xzf` on them **in place**. Your [docs pull request](#open-your-pull-requests) will add your module to this list.

3. Next, users run `feb check-data`, which compares what is on disk with the input files declared in **your module YAML** (see [Getting started, step 5](../getting_started/index.md#5-check-your-input-data)).

4. At run time, FEB mounts `module_specific_input_data/my-module/` into your container at `/mnt/module_specific_in`, and `shared_input_data/` at `/mnt/shared_in`.

So your data is correctly packaged when this is true:

> After a user runs `mkdir`, `curl`, and `tar -xzf` in `module_specific_input_data/my-module/`, every file and directory your module YAML expects under `/mnt/module_specific_in` is at the right path, with no extra steps.

### Name the directory after your module

Name the directory under `module_specific_input_data/` after your module's `module_name` in kebab-case (for example `larmip-ais`).

**Exception: modules with several commands that share data.** If several registry entries run the same container with different commands and need the same data, set `input_dir_name` in each of their YAMLs to the shared name. FEB then mounts that directory for all of them. For example, `ipccar5-glaciers` and `ipccar5-icesheets` both set `input_dir_name: "ipccar5"`. The shared name must be a prefix of every module name followed by `-` (`ipccar5` → `ipccar5-*`), because `feb check-data` uses that prefix to match the directory to its modules.

### Paths must match your module YAML

`feb check-data` builds each expected path as `module_specific_input_data/my-module/<value>`. The value comes from the YAML entry for each input that has `container_path: "/mnt/module_specific_in"`:

| Input `type` | Value used for the path |
|---|---|
| `file` | `filename` (a string or a list) |
| `dir` | `default_value` |

For example, `larmip-ais` declares:

```yaml
- name: "scaling-coefficients-dir"
  type: "dir"
  default_value: "ScalingCoefficients"
  mount:
    volume: "module_specific_input"
    container_path: "/mnt/module_specific_in"
- name: "r-functions-dir"
  type: "dir"
  default_value: "RFunctions"
  mount:
    volume: "module_specific_input"
    container_path: "/mnt/module_specific_in"
```

So after extraction, its data directory must contain exactly:

```
module_specific_input_data/larmip-ais/
├── RFunctions/
└── ScalingCoefficients/
```

Files can be in subdirectories. Give the path relative to your module's data directory in `filename`. For example, [fair2-climate](https://github.com/fact-sealevel/facts-module-registry/blob/main/fair2-climate/fair2_climate_module.yaml) declares:

```yaml
- name: "calibration-file"
  type: "file"
  filename: "parameters/calibrated_constrained_parameters.csv"
  mount:
    volume: "module_specific_input"
    container_path: "/mnt/module_specific_in"
```

The file must then be at `module_specific_input_data/fair2-climate/parameters/calibrated_constrained_parameters.csv`, and the module receives `--calibration-file /mnt/module_specific_in/parameters/calibrated_constrained_parameters.csv`.

!!! warning
    Don't set `transform: "filename"` on the mount of a module-specific input that's in a subdirectory. That transform keeps only the file name, so the module would receive `/mnt/module_specific_in/calibrated_constrained_parameters.csv`.

---

## Part 2: Writing your download block

**Check your Zenodo record.** Only your module-specific data should be included in the record. Fingerprint data, location files, and other modules' outputs (such as a climate file) are handled separately, so leave them out even if they're in your module's input directory. For more detail on what should be in the Zenodo record, see [tutorial 1, step 14](build_facts_module_tutorial.md#14-prepare-and-publish-your-modules-input-data).

**Note each archive's URL and size.** You'll need the download URL of each archive that holds module-specific data:
    ```
    https://zenodo.org/records/<record-id>/files/<archive-name>.tgz
    ```
    Zenodo shows each file's size on the record page.

### Compare your data with your module YAML

Your stand-alone module's input directory corresponds to your module's data directory in FACTS: a file at `input/<path>` must end up at `module_specific_input_data/my-module/<path>`.

1. **Check your paths.** For each input your module YAML mounts from `/mnt/module_specific_in`, its path relative to your input directory must equal its `filename` or `default_value` ([Paths must match your module YAML](#paths-must-match-your-module-yaml)). For example, if your module reads `input/parameters/calibrated_constrained_parameters.csv`, the YAML needs `filename: "parameters/calibrated_constrained_parameters.csv"`. If a path doesn't match, fix the YAML.
2. **Look inside each archive without extracting it,** and compare its paths with your input directory:
    ```bash
    curl -fL https://zenodo.org/records/<record-id>/files/<archive-name>.tgz | tar -tzf - | head
    ```

    !!! important
    
        **If every path starts with the same extra folder**, such as `data/`: the archive has a top-level folder, and your download block needs an [`mv` line](#if-your-archive-has-a-top-level-folder). This is common when a stand-alone README extracts the archive at the repository root, see [below](#if-your-archive-has-a-top-level-folder) for how to fix this.

Users of your module in FACTS will download data following the instructions on the [module input data](../getting_started/downloading_input_data.md) page instead of the instructions in your repository README. The next section shows you how to write those instructions.

### The download block

Users copy a **download block** from the [module input data](../getting_started/downloading_input_data.md) page to download and extract a module's data. Write one for your module using this template. You'll add it to that page in [Open your pull requests](#open-your-pull-requests).

````markdown
### my-module

Download size: 12 MB

```bash
mkdir -p data/module_specific_input_data/my-module
curl -L https://zenodo.org/records/<record-id>/files/my_module_project_data.tgz -o data/module_specific_input_data/my-module/my_module_project_data.tgz
tar -xzf data/module_specific_input_data/my-module/my_module_project_data.tgz -C data/module_specific_input_data/my-module
```
````

- Make the heading your module's `module_name` exactly, and link to this heading from your module's README.
- The download size is the compressed size of your archive(s). If there is more than one, give the total and each part, for example `31 MB (two downloads: 6.8 MB + 24.2 MB)`. Zenodo shows each file's size on the record page.
- Repeat the `curl` and `tar` lines for each extra archive. If your module uses a shared `input_dir_name`, use that name in the paths.
- If your archive has a top-level folder, add an [`mv` line](#if-your-archive-has-a-top-level-folder) after its `tar` line.
- Keep each command on one line, and use paths relative to the workspace root (`data/module_specific_input_data/...`) so they match the rest of the page.

#### If your archive has a top-level folder

If every path in your archive starts with the same extra folder, you can keep your Zenodo record instead of publishing a new one. Add a line that moves the contents up a level after extracting. For example, for an archive that wraps everything in `data/`:

```bash
tar -xzf data/module_specific_input_data/my-module/my_module_project_data.tgz -C data/module_specific_input_data/my-module
mv data/module_specific_input_data/my-module/data/* data/module_specific_input_data/my-module/ && rmdir data/module_specific_input_data/my-module/data
```

---

## Part 3: Testing and submitting

### Test your download block

To test your download block, run it the way a user would: in a FACTS workspace, with your module YAML in the workspace's registry.

#### Set up a FACTS workspace

These are the same steps as [Getting started, steps 1–2](../getting_started/index.md#1-install-the-required-software), which has more detail.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) (which runs FEB) and git (which `feb init` uses to clone the module registry). To run your module end to end, you also need Docker. See [Installation](../getting_started/installation_instructions.md) for links to installation guides.
2. Confirm that FEB runs. You don't need to install it: `uvx` downloads and runs it from GitHub on demand.
   ```bash
   uvx --refresh --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb --help
   ```
3. Create a workspace directory, move into it, and run `feb init`. This creates an `experiments/` directory and clones the [facts-module-registry](https://github.com/fact-sealevel/facts-module-registry) into `facts-module-registry/`.
   ```bash
   mkdir facts-workspace
   cd facts-workspace
   uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb init
   ```

**✓ Checkpoint:** `feb --help` printed a list of FEB commands, and your workspace contains `experiments/` and `facts-module-registry/`. Run the remaining commands from your workspace root.

#### Add your module YAML to the new workspace

If your module's YAML is already merged into `facts-module-registry`, `feb init` cloned it, so skip this step.

Otherwise, copy your module's registry entry directory (directory named after your module containing the module YAML described in the [module requirements](module_requirements.md#5-an-entry-in-the-facts-module-registry)) into your workspace's copy of the registry, so `feb` can find it. From your workspace root:
   ```bash
   cp -r <path-to-your-facts-module-registry-clone>/my-module facts-module-registry/
   ```

#### Run your download block

Run your download block exactly as you'll submit it, in a clean directory, so that leftover files can't hide a problem. From your workspace root:

```bash
mkdir -p block-test/data/shared_input_data
cd block-test
# Paste your download block's commands here, unchanged.
feb check-data --data-dir data --module-registry ../facts-module-registry
```

Every module-specific input for your module should show ✓, and your directory should **not** be listed as unrecognized. If it is listed as unrecognized, the directory name doesn't match your `module_name` or `input_dir_name` ([Name the directory after your module](#name-the-directory-after-your-module)). If an input shows ✗, fix the block (or your YAML, then copy it into your workspace's registry again) and run it again in a new clean directory.

!!! note
    `feb check-data` skips inputs whose path it can't work out without an experiment config, such as inputs whose filename depends on options. Check those by hand, or by running your module end to end (below).

Keep two things for your pull request descriptions:

- The `feb check-data` output.
- A listing of each archive:
  ```bash
  tar -tzf data/module_specific_input_data/my-module/<archive-name>.tgz | head -20
  ```

Then go back to your workspace root (`cd ..`). You can delete `block-test/` once your pull requests are merged.

#### Run your module end to end (recommended)

Using the downloaded `block-test/` data, set up and run a small experiment that includes your module (see [Getting started, step 6](../getting_started/index.md#6-configure-an-experiment)). This catches path problems that `feb check-data` can't, such as option-dependent filenames. `feb setup-experiment` needs **absolute** paths to the data directories, so from your workspace root pass:

```bash
--module-specific-input-data "$(pwd)/block-test/data/module_specific_input_data" \
--shared-input-data "$(pwd)/block-test/data/shared_input_data"
```

If your module uses another module's output, such as `gsat.nc` from a climate step, the experiment has to include that module as well, and `block-test/` needs that module's input data too. A page of example FACTS data for module development (climate, sea-level and totaled outputs) is planned. This step will link to it once it exists.

<!-- TODO: shared_input_data/ is empty in block-test/. Decide what (if anything) contributors need there for a run once the fingerprint data moves into its own module, then update this step. -->
<!-- TODO: link to the FACTS Example Data page once it exists. -->



## Open a PR to add your block to the docs site

Open a pull request to this docs site's repo ([fact-sealevel.github.io](https://github.com/fact-sealevel/fact-sealevel.github.io)) that changes **only** [`docs/getting_started/downloading_input_data.md`](https://github.com/fact-sealevel/fact-sealevel.github.io/blob/main/docs/getting_started/downloading_input_data.md). Paste your download block at the end of the **Module-specific input data** section, which is the end of the file, with a blank line before it.


From the command line:

1. Fork and clone the repository, and create a branch. With the [GitHub CLI](https://cli.github.com/):
    ```bash
    gh repo fork fact-sealevel/fact-sealevel.github.io --clone
    cd fact-sealevel.github.io
    git switch -c add-my-module-data
    ```
2. Paste your download block at the end of `docs/getting_started/downloading_input_data.md`.
3. Commit and push:
    ```bash
    git add docs/getting_started/downloading_input_data.md
    git commit -m "Add download instructions for my-module"
    git push -u origin add-my-module-data
    ```
4. Open this link, replacing `<your-username>` and the branch name. It opens a pull request with the description template already filled in:
    ```text
    https://github.com/fact-sealevel/fact-sealevel.github.io/compare/main...<your-username>:add-my-module-data?quick_pull=1&template=module_input_data.md
    ```

In the pull request description, link to your module's registry entry or registry pull request.

??? example "Pull request description template"

    ````markdown
    --8<-- ".github/PULL_REQUEST_TEMPLATE/module_input_data.md"
    ````

### Final checklist

- [ ] The data uses stable, portable file formats (no `pickle`, `joblib`, `.rds`, or `.RData` files)
- [ ] The data directory name matches `module_name`, or a shared `input_dir_name` that is a prefix of each module name
- [ ] Every module-specific `file` / `dir` input in the YAML exists at `module_specific_input_data/my-module/<filename or default_value>` after extraction
- [ ] The archive has no extra top-level folder (or, for an already-published archive, the download commands include the `mv` line) and no `.DS_Store`, `._*`, or `__MACOSX` files
- [ ] No new files in `shared_input_data/`, and no files that another module produces at run time
- [ ] `feb check-data` passes after running your download block in a clean directory
- [ ] The Zenodo record is published, and the URL(s) work without logging in
- [ ] Instructions for generating the data are in, or linked from, the Zenodo description
- [ ] The URL(s) are listed in the module YAML header comment in `facts-module-registry`
- [ ] Download commands are added to `docs/getting_started/downloading_input_data.md` on the docs site

Questions? We are happy to help with this process! Please don't hesitate to raise an issue on GitHub or ask a question in the FACTS Slack workspace!
