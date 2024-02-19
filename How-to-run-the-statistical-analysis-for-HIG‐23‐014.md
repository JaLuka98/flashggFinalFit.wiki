Current status: No in/out splitting, but that is the only thing missing. We include preEE/postEE and all mass points with many systematics!

## Tree2WS

We describe the commands to convert the merged root NTuples from HiggsDNA into workspaces in this section.

### Data

```
mkdir ../input_output_2022
python trees2ws_data.py --inputConfig config_2022.py --inputTreeFile <path_to_allData_2022.root> --outputWSDir ../input_output_2022/
mv ../input_output_2022/ws/allData_2022.root ../input_output_2022/ws/allData.root
```
Replace `<path_to_allData_2022.root>` with the appropriate path to the completely merged root file (result of `prepare_output_file.py` from the HiggsDNA postprocessing steps.

NOTE: This needs to be finalised, but we should probably split the data into the years 2022preEE and 2022postEE as well. Quickcopy these commands here, organise later

python trees2ws_data.py --inputConfig config_2022.py --inputTreeFile /.automount/net_rw/net__scratch_cms3a/spaeh/private/PhD/analyses/early_Run3_Hgg/HiggsDNA/earlyRun3_production_v13/data/earlyRun3_NTuples_Jan24_v13_data/preEE/root/Data/allData_2022.root --outputWSDir ../input_output_2022Data/ws_2022preEE/

python trees2ws_data.py --inputConfig config_2022.py --inputTreeFile /.automount/net_rw/net__scratch_cms3a/spaeh/private/PhD/analyses/early_Run3_Hgg/HiggsDNA/earlyRun3_production_v13/data/earlyRun3_NTuples_Jan24_v13_data/postEE/root/Data/allData_2022.root --outputWSDir ../input_output_2022Data/ws_2022postEE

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

NB: Please do not forget that the Background step is not fully pythonised yet, so you have to `make` before you can use it.

Run the background fTests to determine the set of functions that enter the envelope (plus the nominal best fit) on the data sidebands using
```
python RunBackgroundScripts.py --inputConfig config_2022.py --mode fTestParallel
```
You can check the plots in `outdir_earlyAnalysis` to see if they make sense.

## Signal

Run the following steps in succession to build the signal models.

```
python RunSignalScripts.py --inputConfig config_2022preEE.py --mode fTest --modeOpts "--doPlots"
python RunSignalScripts.py --inputConfig config_2022postEE.py --mode fTest --modeOpts "--doPlots"
```

```
python RunSignalScripts.py --inputConfig config_2022preEE.py --mode calcPhotonSyst
python RunSignalScripts.py --inputConfig config_2022postEE.py --mode calcPhotonSyst
```

```
python RunSignalScripts.py --inputConfig config_2022preEE.py --mode signalFit --groupSignalFitJobsByCat --modeOpts "--doPlots"
python RunSignalScripts.py --inputConfig config_2022postEE.py --mode signalFit --groupSignalFitJobsByCat --modeOpts "--doPlots"
```

```
python RunPackager.py --cats auto --exts earlyAnalysis_2022preEE,earlyAnalysis_2022postEE --mergeYears --inputWSDir ../input_output_2022preEE/ws_signal/
```

## Datacard

```
python RunYields.py --inputWSDirMap 2022preEE=../input_output_2022preEE/ws_signal,2022postEE=../input_output_2022postEE/ws_signal --cats auto --procs auto --doSystematics --batch local --ext earlyAnalysis --mergeYears --skipZeroes
python makeDatacard.py --years 2022preEE,2022postEE --ext earlyAnalysis --prune --pruneThreshold 0.0001 --doSystematics --doMCStatUncertainty
```

## Combine

### Performing the actual final fit

```
python RunText2Workspace.py --mode mu_inclusive_wsyst --batch local
```

```
python RunFits.py --inputJson inputs.json --mode mu_inclusive_wsyst --batch condor
```

```
python CollectFits.py --inputJson inputs.json --mode mu_inclusive_wsyst
```

```
plot1DScan.py runFits_mu_inclusive_wsyst/profile1D_syst_r.root --y-cut 20 --y-max 20 --output r_statsyst --POI r --translate ../Plots/pois_mu.json --main-label "Expected" --main-color 1 --others runFits_mu_inclusive_wsyst/profile1D_statonly_r.root:"Stat only":2 --logo-sub "Work in Progress"
```

### Impacts

```
combineTool.py -M Impacts -d Datacard_mu_inclusive_wsyst.root -m 125 --doInitialFit --robustFit 1 -t -1 --setParameters r=1 --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2
```

```
combineTool.py -M Impacts -d Datacard_mu_inclusive_wsyst.root -m 125 --robustFit 1 --doFits -t -1 --setParameters r=1 --parallel 24 --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2
``

## Plotting and checks
