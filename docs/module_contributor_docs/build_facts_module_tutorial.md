# Tutorial 1: Building the `gopher-buckets` module
![Gophers contemplating their contribution to sea-level change.](../assets/images/15eraas.sp_-1100x581.jpg){width="300", align=right}

!!! note
    By the end of this tutorial, we will have created a working module with all of the necessary components listed in the module requirements [document](module_requirements.md). You can find the repository created in this tutorial [here](https://github.com/fact-sealevel/gopher-buckets).

In this tutorial, we will demonstrate how to build a new FACTS module. We'll take a pretend example, the contribution of gophers dumping buckets of water into the ocean, to sea-level change. 

In our made-up example, gophers around the world engage in the activity of dumping buckets of water into the ocean (and this is not captured by any other physical process). We will call it `gopher-buckets` 🙂. 

The process is temperature-dependent and the effect of gophers on sea-level is also modified by the availability of buckets small enough to be carried by a gopher. In our model bucket size is represented by a random variable, $P$ and temperature by a random variable, $T$. For the sake of the example, this is a spatially uniform process and our module will generate projections of global mean sea level (GMSL) change due to gophers. ¯\\__(ツ)_/¯

Our example module will take input data, including a dataset of temperature projections (generated in the climate step of a FACTS experiment) and a dataset representing $$P$$, and several parameters. To be a FACTS module, it must meet the requirements listed in the FACTS module requirements [document](module_requirements.md). We'll now go through creating the module and satisfying each of the requirements. 

## 1. Create a repository for the module using the [module-template](https://github.com/fact-sealevel/module-template) in the fact-sealevel GitHub organization
- Click 'Use this template' -> 'Create new repository'
![Module template screenshot](../assets/images/module_template_screenshot.png){width="500", align=center}
- Go through repository creation steps, adding a name, description, etc. 
![Create module screenshot](../assets/images/create_gopher_bucket_module_screenshot.png)
- Set the repository's visibility to **Public**. FACTS modules must be in a public repository ([requirement 1](module_requirements.md#1-a-public-github-repository)). You can create it under your own GitHub account or in the fact-sealevel organization.

We've just created a repository based on the provided template. It comes with several files pre-populated. Most won't need to be edit to match the name of our module but some will. 

For a more detailed explanation of the different components and files in the module template, see the [module template overview](module_template_overview.md) page.

## 2. Clone the repo locally and open in a text editor or IDE
- We've just created a repository based on the provided template. It comes with several files pre-populated. Most won't need to be edit to match the name of our module but some will. 

## 3. Update `pyproject.toml`
In `pyproject.toml`, set the project name on line 2 to `"gopher-buckets"`. Also add a description and update the author name and email.

Line 16 defines the module's command. The template already points it at the `main()` function in `cli.py`: `module-template = "module_template.cli:main"`. Once you rename the package folder to `src/gopher_buckets/` (step 4), change this line to `gopher-buckets = "gopher_buckets.cli:main"`.

<figure markdown="span">
![pyproject.toml file](../assets/images/annotated_pyproject_template.png){width=500}
<figcaption>Screenshot of pyproject.toml file with highlights on lines that need to be updated from the initial module template.</figcaption>
</figure>

## 4. Update module name elsewhere in project
There are a few other locations where the original module name is hardcoded:

1. Rename the folder: `src/module_template/` becomes `src/gopher_buckets/`
2. In `src/gopher_buckets/__init__.py`: Replace "module-template" with "gopher-buckets" (or just delete this print statement)
3. In the `Dockerfile`, replace instances of `"module-template"` with `"gopher-buckets"` (Lines 5 and 19). 


## 5. Add module dependencies
This is where we will add any packages that our module imports to the project virtual environment. The template comes with one dependency, [Click](https://click.palletsprojects.com/en/stable/), which is used to build the module's command-line tool.

The template's read and write functions in `io.py` use [Xarray](https://docs.xarray.dev/en/stable/) and write netCDF files, so add Xarray and netCDF4 before using them:
```
uv add xarray netcdf4
```

For any other package your module imports, run `uv add <package name>`. For example:
```
uv add numpy
```

Then, run `uv sync`. You'll see that this updates the `pyproject.toml` and `uv.lock` files with the dependencies we just added.

## 6. Write / add module scripts
Now add the model's code to `src/gopher_buckets`. The module template provides `io.py`, which contains functions to read and write the projections associated with a FACTS experiment, such as `read_climate()` and `write_gmsl_projections()`. In the gopher-buckets module, we use `read_climate()` to read the climate data file and `write_gmsl_projections()` to write the module output.

The template doesn't include a `utils.py`. For this tutorial, we add one with a `make_gmsl_projection_ds()` function that assembles the generated samples into the `xarray.Dataset` that `write_gmsl_projections()` expects. See [`utils.py`](https://github.com/fact-sealevel/gopher-buckets/blob/main/src/gopher_buckets/utils.py) in the gopher-buckets repository.

## 7. Make the CLI wrapper
We now have a module representing our physical model but no entrypoint. For this, we need to build the CLI tool. The module template comes with a pre-added dependency, Click, and a script, `cli.py` that we will use. 
!!! note

    In this example, we demonstrate using the Click CLI tool. If you prefer to use [argparse](https://docs.python.org/3/library/argparse.html), or another tool, feel free to do that as well.

For every parameter, input and output file in the module, we need to add a Click CLI command option. Once your module scripts are in the `src/module_name/`, build out `cli.py` to have options for all necessary parameters. Pass all options to a `main()` function. Inside the main function, you can call your module functions. For a finished example, see [`cli.py`](https://github.com/fact-sealevel/gopher-buckets/blob/main/src/gopher_buckets/cli.py) in the gopher-buckets repository.

Check that every parameter, input file and output file appears as an option:

```bash
uv run gopher-buckets --help
```

Keep this output handy. You'll use it to write your module's registry entry.

## 8. Make a Docker Container
We will now create a `Dockerfile` object for our module. First, double-check that there is a `Dockerfile` in your repository. You will need to update a few lines with the name of your module. Then, ensure Docker is running on your machine. Finally, from the root directory, run `docker build -t gopher-buckets .`

You should see an output like this:
![build docker image](../assets/images/build_docker_image_screenshot.png)

!!! caution
    The steps above work in *many* cases but not all. Creating a docker container can get much more complicated so the standard file provided in the template may need tweaking. If you run into trouble, raise an issue or post in the slack! 

## 9. Try running your module locally
Run locally in the docker container we just created:
```
docker run --rm \
    -v ./data/input:/input/:ro \
    -v ./data/output:/output \
    "gopher-buckets" \
    --scenario="ssp126" \
    --climate-data-file="/input/climate.nc" \
    --bucket-size-input-file="/input/bucket_size.csv" \
    --baseyear=2005 \
    --pyear-start=2020 \
    --pyear-end=2150 \
    --pyear-step=10 \
    --nsamps=500 \
    --rng-seed=1234 \
    --coef-a=0.5 \
    --coef-b=0.25 \
    --coef-c=1.01 \
    --coef-m=0.1 \
    --coef-n=0.01 \
    --output-gslr-file="/output/gslr.nc"
```

If it runs successfully, output data will be written in `./data/output`.

!!! note "Local paths vs. FACTS experiment paths"
    This example mounts data at `/input` and `/output`, which is the convention for running a module on its own (for example, in your README). When FEB runs your module as part of an experiment, it uses the mount points from the module registry instead: `/mnt/module_specific_in`, `/mnt/shared_in` and `/mnt/out`. Files from the climate step are read from `/mnt/out`, using `external_volume` in the module YAML; don't add a separate mount such as `/mnt/climate` to a registry entry.

    So that both layouts work, make your CLI take full file paths rather than assuming a directory.

!!! note "Seed flag"
    The gopher-buckets example uses `--rng-seed`. For new modules, we recommend naming the flag `--seed`, however, a name like `--rng-seed` is acceptable **as long as it is accompanied by `source: "module_input.options.seed"` in the module YAML. This is necessary for FEB to know how to interpret the flag.

## 10. Format
Make sure justfile is present, run `just validate`. It may bring up some errors that you need to fix.
Check back soon for instructions on how to bypass and/or modify the checks in this file. 

## 11. Update the README and CHANGELOG
The template's `README.md` describes the template itself. Replace it with a description of your module. See the [gopher-buckets README](https://github.com/fact-sealevel/gopher-buckets) for an example. Include:

- what the module projects, and the model or method behind it
- an example `docker run` command (like the one in step 9)
- how to build the container locally

In `CHANGELOG.md`, list your changes under `## [Unreleased]`. When you issue a release, that heading becomes the version number.

## 12. Enable GitHub Actions

The module template comes with two GitHub Actions already configured but not enabled. The first, `pythonpackage.yaml`, runs linting and formatting. The second, `container.yaml`, is most important. It builds the module's Docker container image and publishes it to [GitHub Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) under the account or organization that owns the repository, as `ghcr.io/<owner>/<repository-name>`. For example, the tutorial repository's image is `ghcr.io/fact-sealevel/gopher-buckets`; if you created the repository under your own account, yours is `ghcr.io/<your-username>/gopher-buckets`. This image path is what users and FEB pull to run the module, so they don't need to download its source code.

The files are currently in a directory called `.github/inactive-workflows`. Rename this to `.github/workflows`, then push the change to GitHub (step 13). The `container` workflow runs only when changes reach the `main` branch (or when you push a version tag), so your module's image is built once your changes are merged into `main`.

!!! tip
    If the `container` workflow fails with a permissions error when pushing the image, go to your repository's **Settings → Actions → General → Workflow permissions**, select **Read and write permissions**, and re-run the workflow.

### Make the container image public
The first time the workflow publishes your image, GitHub creates the package as **private**, even if your repository is public. Users and FEB can't pull a private image, so check its visibility once the workflow has run:

1. On GitHub, open your profile (or organization) page and go to the **Packages** tab, then select your module's package.
2. Select **Package settings**. Under **Danger Zone**, select **Change visibility** and choose **Public**.
3. Confirm that anyone can pull the image by logging out of the GitHub Container Registry and pulling it. The `edge` tag is built from your `main` branch. Log back in afterwards if you use `ghcr.io` for other images.
   ```bash
   docker logout ghcr.io
   docker pull ghcr.io/<owner>/gopher-buckets:edge
   ```

## 13. Push to GitHub
Congrats! We've just created a working FACTS 2 module! 
You'll now want to push your work to GitHub. Work on a feature branch rather than committing directly to `main`:

```bash
git switch -c my-feature-branch   # skip if you're already on a feature branch
git add <files>
git commit -m "Describe your changes"
git push origin my-feature-branch
```

Then open a pull request into `main` on GitHub. Once the pull request is merged into `main`, the `container` workflow builds your module's container image and publishes it with the `edge` tag. After it has run, [make the image public](#make-the-container-image-public).

## 14. Prepare and publish your module's input data
If your module reads its own input data, prepare it and publish it in a Zenodo record now, following the [module input data guidelines](module_input_data_guidelines.md). Later, the [Packaging module input data](packaging_module_input_data.md) tutorial shows you how to write the commands FACTS users will run to download it.

In some existing FACTS [modules](https://github.com/fact-sealevel/fittedismip-gris), you will see a grd-fingerprint data archive listed alongside the module's input data. This is leftover from a previous way of applying gravitational, rotational, and deformational fingerprinting and is no longer needed here.

### Choose what goes in the archive
For gopher-buckets, `data/input/` holds two files:

- `bucket_size.csv` is a CSV file, which is a [portable format](module_input_data_guidelines.md#1-use-stable-portable-file-formats).
- `climate.nc` comes from another module at run time, so it [stays out of the archive](module_input_data_guidelines.md#3-include-only-module-specific-data).
- `bucket_size.csv` sits at the top of `data/input/`, so its path in the module YAML will be `bucket_size.csv` ([guideline 2](module_input_data_guidelines.md#2-organize-the-data-the-way-your-module-reads-it)).

### Build the archive
Build the archive from **inside** your input directory ([guideline 5](module_input_data_guidelines.md#5-dont-wrap-the-contents-in-an-extra-top-level-folder)), leaving out junk files ([guideline 6](module_input_data_guidelines.md#6-keep-archives-free-of-junk-files)). For gopher-buckets, from the repository root:

```bash
cd data/input
COPYFILE_DISABLE=1 tar --exclude='.DS_Store' -czf ../../gopher_buckets_project_data.tgz bucket_size.csv
cd -
```
(COPYFILE_DISABLE=1 is a macOS specific setting to prevent extra metadata from being included)

If all the files in your input directory belong in the archive, use `*` instead of listing them. Don't commit the archive to your repository; you'll upload it to Zenodo.

Check the contents. Each path should start with one of your own files or directories (a `./` at the start is harmless), and there should be no junk files:

```
$ tar -tzf gopher_buckets_project_data.tgz
bucket_size.csv
```

Not this:

```
$ tar -tzf gopher_buckets_project_data.tgz
input/bucket_size.csv          <- users would end up with gopher-buckets/input/bucket_size.csv
```

### Publish the archive on Zenodo
Publish the archive(s) in a Zenodo record. In the [registry tutorial](submit_module_to_fmr_tutorial.md), you'll list the record's download URLs at the top of your module YAML.

1. Create a new upload on [Zenodo](https://zenodo.org), upload your `.tgz` file(s), add a title, description, authors, and license, then **publish**. In the description, include or link to instructions for generating the data (required; see [Module requirements](module_requirements.md#4-publicly-archived-input-data)).

    !!! tip "No Zenodo account?"
        We're happy to upload the record for you in the fact-sealevel Zenodo community. Reach out on GitHub or in the FACTS Slack workspace.

2. Copy the download URL of each file. Use this form:
   ```
   https://zenodo.org/records/<record-id>/files/<archive-name>.tgz
   ```
3. Update your module's README so that its setup instructions download the data from the record into your input directory, for example:
   ```bash
   mkdir -p ./data/input
   curl -L https://zenodo.org/records/<record-id>/files/<archive-name>.tgz | tar -xz -C ./data/input
   ```

To update your data later, publish a new version of the record ([guideline 7](module_input_data_guidelines.md#7-publish-the-data-with-a-doi-and-instructions-for-generating-it)).

## 15. Check that your module is ready to release
Before you issue a release, go through the [ready-to-release checklist](index.md#step-3-build-your-module) at the end of step 3 of the contributor steps. Then continue with [step 4: Issue a release](index.md#step-4-issue-a-release).

## Recap
In this tutorial, we created a working command line application that generates projections of global mean sea level change due to a made-up physical process, gophers dumping water into the ocean. Our module has its own GitHub repository and a Dockerfile that builds the image associated with the module's software dependencies. We enabled GitHub Actions that builds the image and uploads it to the container registry. 

Head to the [tutorial 2](submit_module_to_fmr_tutorial.md) to learn how to make an entry in the FACTS-module-registry for the module we've just created.
