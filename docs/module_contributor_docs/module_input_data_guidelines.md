# Module input data guidelines

If your module reads its own input data, that data is published in a public archive, and FACTS users download it into their workspace before running an experiment. These guidelines describe how to prepare and package the data so it works for them. [Tutorial step 14](build_facts_module_tutorial.md#14-prepare-and-publish-your-modules-input-data) walks through applying them to an example module, and [Packaging module input data](packaging_module_input_data.md) covers writing the commands users run to download the data.

If you're unsure about any of these, reach out to the FACTS development team. We're happy to help.

## 1. Use stable, portable file formats
The data you archive must read the same way on every platform and with any reasonable version of the software that reads it. That way, a user who downloads it years from now, on a different machine, gets the same results.

- **Suitable:** open, documented formats with stable specifications, such as NetCDF (`.nc`), HDF5, CSV, and plain text. For modules written in Python, NumPy `.npy` files of numeric arrays are also fine.
- **Model files** saved in a library's documented, non-executable format (such as XGBoost or LightGBM JSON) are fine, if your container pins the library version and your Zenodo description names that library and version.
- **Not suitable:** language-specific serialized objects whose behavior can depend on the version of the software or packages that wrote or read them, such as Python `pickle` / `joblib` files or R `.rds` / `.RData` files. If your module currently reads one of these, convert the data to a portable format and update the module to read that instead.

## 2. Organize the data the way your module reads it
Your module's input directory (for example, `data/input/`) becomes the module's own data directory in a FACTS workspace, `module_specific_input_data/<module_name>/`, which FEB mounts into the container at `/mnt/module_specific_in`. Each file's path relative to your input directory is the path you'll give in your module YAML ([details](packaging_module_input_data.md#paths-must-match-your-module-yaml)). Files can be in subdirectories, for example `parameters/calibrated_constrained_parameters.csv`.

## 3. Include only module-specific data
- **Leave out shared inputs.** Your module *can* use the fingerprint directory (`FPRINT`) and the user's location file, which FACTS provides at `/mnt/shared_in`, but they don't go in your archive.
- **Leave out files produced by other modules at run time**, such as a climate file from the climate step. In a FACTS experiment these come from the other module's output, not from input data.

## 4. Use gzipped tarballs with descriptive names
- Use a gzipped tar archive (`.tgz` or `.tar.gz`), the same format as the existing modules.
- We suggest naming archives `<module_name_snake_case>_<purpose>_data.tgz`, for example `fair2_climate_project_data.tgz` or `tlm_sterodynamics_preprocess_data.tgz`. This isn't required, but a descriptive name tells users what they're downloading.
- You can split data into several archives, for example by preprocess / fit / project stage, or to keep one very large file separate. Each archive must extract into your module's data directory, and two archives must never contain the same path.

## 5. Don't wrap the contents in an extra top-level folder
Build each archive from **inside** your input directory, so that its paths start with your own files and directories, not with a wrapping folder such as `data/` or `input/`. A `./` at the start of each path is harmless.

Do this:
```
$ tar -tzf my_module_project_data.tgz
input_file_a.nc
input_file_b.csv
lookup_tables/
lookup_tables/table1.txt
```

Not this:
```
$ tar -tzf my_module_project_data.tgz
data/input_file_a.nc          <- users would end up with my-module/data/input_file_a.nc
...
```

If you've already published an archive with a top-level folder, you can keep it: the download commands can [move the contents up a level](packaging_module_input_data.md#if-your-archive-has-a-top-level-folder).

## 6. Keep archives free of junk files
Leave out `.DS_Store`, `__MACOSX/`, and other scratch files. On macOS, `tar` can add `._*` AppleDouble files; `COPYFILE_DISABLE=1` stops this. From inside your input directory:

```bash
COPYFILE_DISABLE=1 tar --exclude='.DS_Store' -czf ../my_module_project_data.tgz *
```

List specific files and directories instead of `*` if some files in your input directory don't belong in the archive (guideline 3), or to split the data into several archives.

## 7. Publish the data with a DOI and instructions for generating it
Publish your archive(s) in a public record with a DOI ([requirement 4](module_requirements.md#4-publicly-archived-input-data)). We recommend [Zenodo](https://zenodo.org); [tutorial step 14](build_facts_module_tutorial.md#publish-the-archive-on-zenodo) shows how.

- The record's description must include or link to instructions for generating the data.
- The files must download without logging in.
- Each new **version** of a Zenodo record gets its own record ID. If you update your data later, publish a new version and update the URLs in your module YAML and on the [module input data](../getting_started/downloading_input_data.md) page at the same time.
