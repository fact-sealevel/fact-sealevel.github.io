# Module requirements

A module must meet these requirements before it can be added to FACTS. Each one links to the step or tutorial that covers it; for the overall order, see the [contributor steps](index.md#steps). If you're unsure about any of these, reach out to the FACTS development team. We're happy to help.

## 1. A public GitHub repository
The repository can be in the fact-sealevel GitHub organization or under your own GitHub account. Either way, it must be public and have GitHub Actions enabled, so that the module template's workflow can build and publish its container image (see [requirement 3](#3-a-docker-container-image)).

Covered in [step 2](index.md#step-2-create-a-repository-for-your-module).

## 2. A command-line interface
The module runs as a command-line application, with an option for every parameter, input file and output file. Existing modules use [Click](https://click.palletsprojects.com/en/stable/), which we recommend, but [argparse](https://docs.python.org/3/library/argparse.html) or another tool is fine.

Covered in [tutorial step 7](build_facts_module_tutorial.md#7-make-the-cli-wrapper).

## 3. A Docker container image
The repository has a Dockerfile that builds a container image of the module, and the image is published to GitHub Packages. The module template's GitHub Actions publish the image for you, under the account or organization that owns the repository: `ghcr.io/<owner>/<module-name>`. This is the image path your module YAML points to.

The image must be **public**, so that FEB and other users can pull it without logging in.

Covered in tutorial steps [8](build_facts_module_tutorial.md#8-make-a-docker-container) and [12](build_facts_module_tutorial.md#12-enable-github-actions).

## 4. Publicly archived input data
If the module reads its own input data, the data must be publicly archived with a DOI, along with instructions for generating it. We recommend a Zenodo record. If you'd rather archive the data somewhere else, or would like us to create the record in the fact-sealevel Zenodo community, reach out to the FACTS development team.

See the [module input data guidelines](module_input_data_guidelines.md). Covered in [tutorial step 14](build_facts_module_tutorial.md#14-prepare-and-publish-your-modules-input-data) and [Packaging module input data](packaging_module_input_data.md).

## 5. An entry in the FACTS module registry
The [FACTS module registry](https://github.com/fact-sealevel/facts-module-registry) has a directory named after the module, containing a module YAML file (for example, `gopher_buckets_module.yaml`). The YAML must follow the same structure as existing entries; start from the [empty module YAML](../fact_sealevel_overview/fmr/empty_module_yaml.md).

Covered in the [registry tutorial](submit_module_to_fmr_tutorial.md). [About module YAML files](../fact_sealevel_overview/fmr/about_module_registry_entry.md) describes each section of the YAML.

## 6. Standard inputs and outputs
The module reads and writes the same kinds of projections as other modules in its step of a FACTS experiment. For example, a module that projects global mean sea-level change reads climate projections and writes GMSL projections. The module template's `io.py` provides functions for reading and writing these objects.

Descriptions of each projection type are in progress on the [FACTS Output Types](facts_projection_objects.md) page.
