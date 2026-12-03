---
icon: lucide/package-plus
---
# Contributing a module to FACTS

These pages are for anyone interested in adding a module to the FACTS2 ecosystem, whether you're building one from scratch or bringing in a model you've already developed elsewhere. Once your module is a command line application that satisfies the [module requirements](module_requirements.md) and has an entry in the [FACTS module registry](https://github.com/fact-sealevel/facts-module-registry), users can include it in experiments they set up with [facts-experiment-builder](https://github.com/fact-sealevel/facts-experiment-builder) (FEB).

## Steps

### Step 1: Check the module requirements
Read the [module requirements](module_requirements.md) to see what a module needs before it can be added to FACTS.

### Step 2: Create a repository for your module
We suggest starting from the [module template](https://github.com/fact-sealevel/module-template) in the fact-sealevel GitHub organization. The [module template overview](module_template_overview.md) explains what each file in the template does. You can find examples of existing modules in the FACTS2 ecosystem [here](https://github.com/orgs/fact-sealevel/repositories).

### Step 3: Build your module
The [module-building tutorial](build_facts_module_tutorial.md) walks through building an example module, from the command-line interface to the Docker container image.

**✓ Checkpoint: Your module is complete and ready to move forward when it satisfies the following:**

- [ ] Module has a public GitHub repository, with the template's placeholder name replaced by your module's name (in `pyproject.toml`, the `src/` folder and the `Dockerfile`),
- [ ] There is a command-line option for every parameter, input file and output file, all listed by `--help`,
- [ ] Module repository contains a `Dockerfile` that builds without errors (`docker build -t <module-name> .`),
- [ ] You can complete local run in the container that reads your inputs and writes output files ([tutorial step 9](build_facts_module_tutorial.md#9-try-running-your-module-locally)),
- [ ] Outputs written by the module are in the same form as other modules in its step of a FACTS experiment, written with the template's `io.py` functions or equivalent ([requirement 6](module_requirements.md#6-standard-inputs-and-outputs)),
- [ ] Checks executed by running `just validate` pass successfully, 
- [ ] GitHub Actions are enabled, with the `container` workflow succeeding on your latest push to `main`
- [ ] Module repository has a public container image that you can pull without logging in ([Make the container image public](build_facts_module_tutorial.md#make-the-container-image-public))
- [ ] A `README.md` describing the module and how to run it, and a `CHANGELOG.md` entry for the version you're about to release,
- [ ] If your module reads its own input data, the input data follows the established [guidelines](module_input_data_guidelines.md) and is archived as a publicly-available Zenodo record, or equivalent ([tutorial step 14](build_facts_module_tutorial.md#publish-the-archive-on-zenodo)).

### Step 4: Issue a release
Your module's registry entry points to a versioned container image, so the module needs a tagged release. You can read more about managing GitHub releases [here](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository). We recommend using [semantic versioning](https://semver.org/) to label your releases, meaning that your first release would be `0.1.0`. If you are unsure about this process, feel free to reach out to a member of the FACTS development team and we are happy to help.

### Step 5: Draft your module's registry entry
A module registry entry is how the [facts-experiment-builder](https://github.com/fact-sealevel/facts-experiment-builder) communicates with FACTS modules. Write a module YAML and open a draft pull request in the [FACTS module registry](https://github.com/fact-sealevel/facts-module-registry). See the [registry tutorial](submit_module_to_fmr_tutorial.md) for a walk-through of the steps included in this process.

### Step 6: Add your module's input data to the download page (if needed)
If your module reads input data, write the commands users will run to download it from your Zenodo record into `module_specific_input_data/<your-module>/`, so they can run your module with no extra steps. [Packaging module input data](packaging_module_input_data.md) walks you through writing and testing these commands with your draft YAML, adding the URL(s) to your YAML, marking your registry PR ready for review, and opening a PR to this docs site with your download commands (see [Open your pull requests](packaging_module_input_data.md#open-your-pull-requests)).

Skip this step if your module only uses the outputs of other modules. In that case, mark your registry PR ready for review once the YAML is complete.

## Modules written in other languages
The examples in these pages use Python, but your module doesn't need to be written in Python. It can be part of FACTS as long as it produces projections that look like the outputs of other FACTS modules and, if applicable, reads projections generated by FACTS modules. One option is a thin Python wrapper around your existing code; see the [emulandice2](https://github.com/fact-sealevel/emulandice2) module for an example. If you're in this situation, reach out to the FACTS development team. We're happy to help bring your module into FACTS.

## Updating your module
FACTS is modular, so changing your module never requires changes to other modules or packages, **only to your module's registry entry**.

!!! important
    If an update changes an input file or argument, you **must** make the matching change in your module's registry entry.

    If the update changes the module's input data, publish a new version of its Zenodo record. Then update the URLs in both the module YAML and the [module input data](../getting_started/downloading_input_data.md) page.

FEB keeps using the previous version of your module until the container image in its module YAML is updated. After making changes, issue a new release, then follow the [registry tutorial](submit_module_to_fmr_tutorial.md) to update your module's YAML and open a pull request with the changes.
