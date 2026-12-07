# Volumetric Segmentation Pipeline

Contact: Mika Rubinov, `mika.rubinov at vanderbilt.edu`

Documentation: <https://mikarubi.github.io/voluseg/>

## Run from Docker Container

Instructions [here](https://github.com/mikarubi/voluseg/blob/master/README-docker.md).

## Installation

Use pip to install:
```sh
pip install git+https://github.com/mikarubi/voluseg.git
```

## Example Usage

1. Download an example dataset folder:
	[Example Dataset](https://www.dropbox.com/sh/psrj9lusohj7epu/AAAbj8Jbb3o__pyKTTDxPvIKa?dl=0)

2. Import package and load default parameters.

3. Execute code sequentially to perform cell detection.

4. The final output is in the file `cells0_clean.hdf5` in the output directory.

## Example Code

```python
# set up
import os
import pprint
import voluseg

# Download sample data
voluseg._tools.download_sample_data("/path/to/input/")

# set and save parameters
filename_parameters = voluseg.step0_define_parameters(
	 dir_input='/path/to/input/downloaded_data/',
	 dir_output='/path/to/output/directory/',
	 registration='high',
	 diam_cell=5.0,
	 f_volume=2.0
)

# load and print parameters
parameters = voluseg.load_parameters(filename_parameters)

# Configure Dask for parallel processing (optional)
parameters["dask_config"] = {
    "n_workers": 1,  # Reduce workers
    "n_cores_per_worker": 2,  # Increase cores per worker
    "memory_limit": "4GB",  # Increase memory limit
    "cluster_type": "local"
}

# Configure Dask and get client
client = voluseg.configure_dask_from_parameters(parameters)
print(f"Dask dashboard available at: {client.dashboard_link}")

pprint.pprint(parameters)

print("process volumes.")
voluseg.step1_process_volumes(parameters)

print("align volumes.")
voluseg.step2_align_volumes(parameters)

print("mask volumes.")
voluseg.step3_mask_volumes(parameters)

print("detect cells.")
voluseg.step4_detect_cells(parameters)

print("clean cells.")
voluseg.step5_clean_cells(parameters)

# Close Dask client
client.close()
```
