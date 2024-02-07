Current status: No in/out splitting, but that is the only thing missing. We include preEE/postEE and all mass points with many systematics!

## Tree2WS

### Data

### MC

Execute
```
source run_tree2ws_earlyAnalysis.sh <path_to_root_dir_of_HiggsDNA_output>
```
to run the tree2ws step for MC sequentially (might take a few minutes, but everything is done for you here).
Please give the path to the `root` directory, created as a result of using the [prepare_output_file.py](https://gitlab.cern.ch/HiggsDNA-project/HiggsDNA/-/blob/master/scripts/prepare_output_file.py?ref_type=heads) routine from HiggsDNA, as a command-line argument to the bash script.
In JLS case, this would be `/net/scratch_cms3a/spaeh/private/PhD/analyses/early_Run3_Hgg/HiggsDNA/earlyRun3_production_v13/signal/earlyRun3_NTuples_Jan24_v13_signal_wSFs/root/`, for example.
Note that the path should contain the trailing slash.

Now, we also prepare the input_output directories by executing
```
bash cp_ws_to_signal_dir.sh ../input_output_2022preEE/
bash cp_ws_to_signal_dir.sh ../input_output_2022postEE/
```
This puts the workspaces (three per process and three per Higgs boson mass) into one single `ws_signal` directory in `../input_output_2022<era>/

## Background

## Signal

## Datacard

## Combine

## Plotting and checks
