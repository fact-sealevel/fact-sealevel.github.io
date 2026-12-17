# FACTS Output Types

A FACTS experiment runs in steps, and each step reads the projections the previous step wrote. A climate module writes temperature projections; sea-level modules read them and write global mean sea-level (GMSL) projections; those are localized and totaled into relative sea-level (RSL) projections; and extreme sea-level (ESL) modules read the totals. Any module can be used in a step, as long as it reads and writes files in the formats on this page.

This page describes each format: the variable names, dimensions, units and attributes your module's files must have, and which of the other modules will read them.

If you're unsure which format applies to your module, reach out to the FACTS development team. We're happy to help.

!!! warning "The climate, GMSL and RSL formats are changing"
    GMSL projections are moving to a new layout that `grd-fingerprint` uses to localize them, described [below](#global-mean-sea-level-gmsl-projections). Most existing modules still write the legacy [GMSL](#legacy-gmsl-layout) and [RSL](#legacy-rsl-layout) layouts. **New modules should use the new layouts.** `facts-total` doesn't read them yet; an update is planned.

    Climate projections are also moving to a [new layout](#climate-projections). `fair-temperature` and `fair2-climate` still write the [legacy climate layout](#legacy-climate-layout), and most sea-level modules only read that one. The next releases of both climate modules will write the new layout, plus [temporary legacy files](#legacy-climate-layout) for modules that haven't been updated.

## Conventions for every format

- **File format:** NetCDF4, one file per output. Give the full path of each output file as a CLI option (for example `--output-gslr-file`), rather than writing into a fixed directory. See [requirement 2](module_requirements.md#2-a-command-line-interface).
- **Years:** integer calendar years, from `--pyear-start` to `--pyear-end` inclusive, every `--pyear-step` years. Every module in an experiment uses the same years. Climate projections are the exception: they usually cover a longer period.
- **Samples:** an integer index `0 … nsamps-1`, with `nsamps` set by the `--nsamps` option. Every module in an experiment uses the same number of samples.
- **Sea-level change:** in millimetres (`units: "mm"`), relative to `--baseyear`. That is, a sample's value is zero in the base year. Write `sea_level_change` as `float64`.
- **Global attributes:** every file records the `scenario` and `baseyear` it was run with, except climate files, which don't have a `baseyear`. We also recommend using the [CF](https://cfconventions.org/) attributes `Conventions`, `title`, `source` (module name and version) and `history` (date and time that dataset was created).

## Climate projections

**Written by:** the climate step (examples of climate modules are [fair-temperature](https://github.com/fact-sealevel/fair-temperature) or [fair2-climate](https://github.com/fact-sealevel/fair2-climate)).
**Read by:** temperature-driven sea-level modules, through the climate file the experiment passes them (for example `--climate-data-file`).

You only write this format if you're developing a climate module. Most contributors only read it. The climate module writes several files; most sea-level modules read the combined one, `climate.nc`, though it is not required that they do (*hint:* the sea-level module will read whichever climate module output, i.e., `climate.nc` or `gsat.nc`, is specified under the `climate-data-file` entry of the module's entry in the [FACTS-module-registry](https://github.com/fact-sealevel/facts-module-registry)).

Each file must have:

| Item | Requirement |
|---|---|
| Location in file | Variables at the root of the file, not in a group |
| Dimensions | `sample`, `year`. Ocean temperature also has `layer` if the module projects more than one ocean layer |
| `sample` | As in [Conventions for every format](#conventions-for-every-format) |
| `year` | Integer calendar years |
| Data type | `float32` |
| Global attributes | `scenario`, and `centered`: the period that values are relative to, for example `1850-1900 mean`. Recommended: `Conventions`, `title`, `source`, `history` |

Use these variable names and units:

| Variable | Description | Units |
|---|---|---|
| `surface_temperature` | Global mean surface air temperature | `degC` |
| `deep_ocean_temperature` | Deep ocean temperature | `degC` |
| `ocean_heat_content` | Ocean heat content | `J` |

`climate.nc` holds all three variables. The other files, such as `gsat.nc`, hold one each.

### Reading climate projections

```python
import xarray as xr

climate = xr.open_dataset(climate_data_file)
gsat = climate["surface_temperature"]  # dims: (sample, year)
```

- **Select dimensions by name**, for example `gsat.sel(year=2050)`, rather than by position. The order of dimensions differs between the new and legacy layouts.
- **Check the scenario.** If your module takes a `--scenario` option, stop with an error if it doesn't match the file's `scenario` attribute.
- **Select the years you need.** The file usually covers more years than your projections.
- **Don't assume a sample count.** Get it from the `sample` dimension, rather than assuming it equals `nsamps`.

### Legacy climate layout

Released versions of `fair-temperature` (up to 0.2.1) and `fair2-climate` (up to 0.1.0) write this layout. Variable names and units are the same as in the new one.

| Item | `climate.nc` | Single-variable files, such as `gsat.nc` |
|---|---|---|
| Location in file | A group named after the scenario, for example `ssp245` | Root |
| Dimensions | `years`, `samples`; ocean temperature from `fair2-climate` also has `layers` | `samples`, `years`, `locations`; ocean temperature from `fair2-climate` also has `layers` |
| `locations`, `lat`, `lon` | Not included | `locations` has length 1 and value `-1`; `lat` and `lon` are `inf` |
| Global attributes | `Scenario`, `Centered` | `Scenario`, `Centered` |

To read `climate.nc` in this layout, open the scenario's group:

```python
climate = xr.open_dataset(climate_data_file, group=scenario)
```

**During the transition**, the next releases of `fair-temperature` and `fair2-climate` will write two extra files in this layout, so that existing sea-level modules keep working:

| File | Same layout as | Output name in the module registry |
|---|---|---|
| `legacy_climate.nc` | `climate.nc` in the table above | `output-legacy-climate-file` |
| `legacy_gsat.nc` | `gsat.nc` in the table above | `output-legacy-gsat-file` |

A sea-level module's registry entry sets which file it reads, in the `climate_step_output` field of its climate input. For example, a module that only reads the legacy layout uses:

```yaml
climate_step_output: "output-legacy-climate-file"
```

The legacy files are temporary, and will be removed once no module in the registry uses them. **New sea-level modules should read the new layout**, with `climate_step_output: "output-climate-file"`. Until the new climate module releases are in the registry, that file is still in the legacy layout, so support both for now. New climate modules should write only the new layout.

## Global mean sea-level (GMSL) projections

**Written by:** sea-level modules (ice sheets, glaciers, land water storage, thermal expansion and so on).
**Read by:** [grd-fingerprint](https://github.com/fact-sealevel/grd-fingerprint), which turns them into RSL projections at each location, and facts-total, which sums them into a global total.

Each file must have:

| Item | Requirement |
|---|---|
| Data variable | `sea_level_change`, `float64`, `units: "mm"`, relative to `baseyear` |
| Dimensions | `sample`, `year`, `budget_term`, `source_region`, in any order |
| `sample`, `year` | As in [Conventions for every format](#conventions-for-every-format) |
| `budget_term` | Length 1: the part of the sea-level budget the file belongs to. One of `"icesheets"`, `"glaciers"`, `"landwaterstorage"`, `"sterodynamics"` or `"verticallandmotion"` |
| `source_region` | One or more regions the contribution comes from, for example `"wais"` or `"rgi01"`. Each value must be a key in your module's fingerprint map (see below) |
| Global attributes | `scenario`, `baseyear`; recommended `Conventions`, `title`, `source`, `history` |

For example, an ipccar5 file holding the West Antarctic ice sheet contribution:

```
<xarray.Dataset> Size: 60kB
Dimensions:           (sample: 500, year: 14, budget_term: 1, source_region: 1)
Coordinates:
  * sample            (sample) int64 4kB 0 1 2 3 4 5 ... 494 495 496 497 498 499
  * year              (year) int64 112B 2020 2030 2040 2050 ... 2130 2140 2150
  * budget_term       (budget_term) <U9 36B 'icesheets'
  * source_region     (source_region) <U4 16B 'wais'
Data variables:
    sea_level_change  (sample, year, budget_term, source_region) float64 56kB ...
Attributes:
    Conventions:  CF-1.11
    title:        Global mean sea-level contribution from WAIS using the ice ...
    source:       FACTS2 ipccar5 0.1.3
    history:      2026-10-16T22:42:20Z: created by FACTS2 pipeline icesheets-...
    baseyear:     2005
    scenario:     ssp585
```

### Choosing `budget_term` and `source_region`

- Use one of the budget terms: `icesheets`, `glaciers`, `landwaterstorage`, `sterodynamics` (thermal expansion and ocean dynamics) or `verticallandmotion`. 
- Define `source_region` in your code, not a CLI option. It represents the region for which your module generates GMSL projections, such as "GIS","WAIS","EAIS","AIS", or IMBIE regions. There can be multiple values along the `source_region` dimension in a single projection dataset. For a module that represents the global contribution of a budget term such as ssp-landwater storage, use "global".
- If your module writes projections that include multiple regions and a totaled projection, i.e., "WAIS", "EAIS", *and* "AIS", be sure to specify `pass_to_total: False` next to the appropriate outputs in the module registry entry so that the projections aren't double-counted in the totaling step. Leave totals out of your fingerprint map, so that passing one by mistake raises an error.

### Fingerprint map

grd-fingerprint scales each `source_region` by a fingerprint to get its contribution at each location. Your module should provide a YAML map from each `source_region` key to a fingerprint file within a single fingerprint dataset. If your module is compatible with multiple fingerprint datasets, there should be a mapping file for each dataset. If you have questions on this step, reach out to the FACTS development team. An entry in a fingerprint mapping file looks like this:

```yaml
<budget_term>:
   <source_region key>:
      fingerprint: FPRINT/<fingerprint file>.nc
```

For more detail, see
[wiring a GMSL module to grd-fingerprint](https://github.com/fact-sealevel/grd-fingerprint/blob/main/wiring_a_gmsl_module.md); it walks through these steps end to end, using ipccar5 as the example.

### Building the dataset

You don't need to build this dataset by hand. The `gopher-buckets` example module's [`make_gmsl_projection_ds()`](https://github.com/fact-sealevel/gopher-buckets/blob/main/src/gopher_buckets/utils.py), used in [tutorial step 6](build_facts_module_tutorial.md#6-write-add-module-scripts), builds it from an array of samples, and you can copy it into your module. Pass a single `source_region` with samples shaped `(sample, year)`, or a list of source regions with samples shaped `(sample, year, region)`. It checks that `budget_term` is one of the allowed values. ipccar5's `make_gmsl_ds`, in [`io.py`](https://github.com/fact-sealevel/ipccar5/blob/wire_in_grd/src/ipccar5/io.py) on the `wire_in_grd` branch, builds the same structure.

`gopher-buckets` writes projections from a single source region:

```python
ds = make_gmsl_projection_ds(
    global_samps=samps,          # shape (sample, year), mm relative to baseyear
    years=targyears,
    scenario=scenario,
    baseyear=baseyear,
    budget_term="landwaterstorage",
    source_region="global",
    module_name="gopher-buckets",
)
```

### Check your output

Before you open a pull request, check each GMSL file your module writes:

```python
import xarray as xr

BUDGET_TERMS = {
    "icesheets",
    "glaciers",
    "landwaterstorage",
    "sterodynamics",
    "verticallandmotion",
}

def check_gmsl_file(path):
    ds = xr.open_dataset(path)
    slc = ds["sea_level_change"]
    assert set(slc.dims) == {"sample", "year", "budget_term", "source_region"}, slc.dims
    assert slc.dtype == "float64", slc.dtype
    assert slc.attrs.get("units") == "mm", slc.attrs.get("units")
    assert ds.sizes["budget_term"] == 1, "write one budget_term per file"
    assert ds["budget_term"].item() in BUDGET_TERMS, ds["budget_term"].item()
    for attr in ("scenario", "baseyear"):
        assert attr in ds.attrs, f"missing global attribute {attr!r}"
```

Also check that every `source_region` your module can write is a key in your fingerprint map. A unit test is a good place for this, so the two can't drift apart.

### Legacy GMSL layout

Most existing modules write GMSL projections in the layout FACTS 1 used. You'll see it if you read their code:

| Item | Value |
|---|---|
| Data variable | `sea_level_change`, `units: "mm"` |
| Dimensions | `samples`, `years`, `locations` |
| `locations` | Length 1, with value `-1` |
| `lat`, `lon` | Variables on `locations`, set to `inf` |

Don't use this layout for new modules.

## Relative sea-level (RSL) projections

**Written by:** grd-fingerprint, from your GMSL projections. Modules that project a local contribution directly, such as vertical land motion modules, write RSL projections themselves.
**Read by:** facts-total, which sums them into a local total for each location.

| Item | Requirement |
|---|---|
| Data variable | `sea_level_change`, `float64`, `units: "mm"`, relative to `baseyear` |
| Dimensions | `sample`, `year`, `location`, in that order |
| `location` | Integer location IDs, from the experiment's location file |
| `lat`, `lon` | Variables on `location`: each location's latitude and longitude |
| Global attributes | `scenario`, `baseyear`; `budget_term` if the file holds one budget term |

### Legacy RSL layout

Existing modules, including grd-fingerprint and facts-total, still write RSL projections with the plural dimension names `samples`, `years` and `locations`, and usually as `float32`. The format is otherwise the same. Don't use this layout for new modules.

## Extreme sea-level (ESL) projections

**Written by:** ESL modules, such as [extremesealevel-pointsoverthreshold](https://github.com/fact-sealevel/extremesealevel-pointsoverthreshold).
**Read by:** users. No other module reads them.

ESL modules read the total local RSL projections that facts-total writes, in the RSL format (currently the [legacy layout](#legacy-rsl-layout)). Their output depends on the statistics the module computes. If you're building an ESL module, reach out to the FACTS development team.
