In order to run the statistical analysis of the differential cross sections for HIG-23-014 proceed as follows starting from the HiggsDNA output. Currently, we have to treat every variable separately cause we lack a proper automatization script. Latter is in development.

## Tree2WS

We describe the commands to convert the merged root NTuples from HiggsDNA into workspaces in this section. Each step has to be run for every variable `<variable>`.

### Data

```
mkdir ../input_output_data_<variable>_2022

python trees2ws_data.py --inputConfig config/config_2022_<variable>.py --inputTreeFile <path_to_allData_2022.root> --outputWSDir ../input_output_data_<variable>_2022/

mv ../input_output_data_<variable>_2022/ws/allData_2022.root ../input_output_data_<variable>_2022/ws/allData.root
```
Replace `<path_to_allData_2022.root>` with the appropriate path to the completely merged root file (result of `prepare_output_file.py` from the HiggsDNA postprocessing steps).

### MC

Execute
```
python faster_tree2ws_condor.py <variable> <path_to_root_dir_of_HiggsDNA_output>
```
to run the tree2ws step for MC in parallel (might take a few minutes, but everything is done for you here).
Please give the path to the `root` directory, created as a result of using the [prepare_output_file.py](https://gitlab.cern.ch/HiggsDNA-project/HiggsDNA/-/blob/master/scripts/prepare_output_file.py?ref_type=heads) routine from HiggsDNA, as a command-line argument to the python script.
Note that the path **must** contain the trailing slash.

Now, we also prepare the input_output directories by executing
```
bash cp_ws_to_signal_dir.sh ../input_output_<variable>_2022preEE/
bash cp_ws_to_signal_dir.sh ../input_output_<variable>_2022postEE/
```
This puts the workspaces (three per gen-level bin per process per Higgs boson mass) into one single `ws_signal` directory in `../input_output_<variable>_2022<era>/`.

## Background

NB: Please do not forget that the Background step is not fully pythonised yet, so you have to `make` before you can use it.

Run the background fTests to determine the set of functions that enter the envelope (plus the nominal best fit) on the data sidebands using
```
python RunBackgroundScripts.py --inputConfig config/config_2022_<variable>.py --mode fTestParallel
```
You can check the plots in `outdir_earlyAnalysis_<variable>` to see if they make sense.

## Signal

Run the following steps in succession to build the signal models.

```
python RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode fTest --modeOpts "--doPlots"
python RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode fTest --modeOpts "--doPlots"
```

```
python RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode calcPhotonSyst
python RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode calcPhotonSyst
```

Run the final step of the signal modelling itself:
```
python RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode signalFit --modeOpts "--doPlots"
python RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode signalFit --modeOpts "--doPlots"
```
Note that this might submit a lot of condor jobs (separately for process x category). You can avoid this by specifying `--groupSignalFitJobsByCat`, this will submit only process-inclusive job per category but this can take longer (obviously).

```
python RunPackager.py --cats auto --exts earlyAnalysis_<variable>_2022preEE,earlyAnalysis_<variable>_2022postEE --mergeYears --inputWSDir ../input_output_<variable>_2022preEE/ws_signal/ --outputExt packaged_<variable>
```

## Datacard

```
python RunYields.py --inputWSDirMap 2022preEE=../input_output_<variable>_2022preEE/ws_signal,2022postEE=../input_output_<variable>_2022postEE/ws_signal --cats auto --procs auto --doSystematics --batch local --ext earlyAnalysis_<variable> --sigModelWSDir ./Models_<variable>/signal --sigModelExt packaged_<variable> --bkgModelWSDir ./Models_<variable>/background --mergeYears --skipZeroes --ignore-warnings
python makeDatacard.py --years 2022preEE,2022postEE --ext earlyAnalysis_<variable> --prune --pruneThreshold 0.001 --doSystematics --doMCStatUncertainty --output Datacard_<variable>
```

Note, run `--ignore-warnings` only in case of sparse bins with no out-of-fiducial phase space events.

## Combine

### Preparation

Start with
```
bash prepareTheDirectory.sh <variable>
```
to copy the models over.

Convert the datacard into a workspace:

```
python RunText2Workspace.py --mode differential_<gen_variable> --common_opts "-m 125.38 higgsMassRange=122,128" --batch local --ext <variable>
```

---

### Creating the workspace
Note that variations of nuisances in bins with less than 100 events have been deactivated during the production of the datacard.
To create the workspace for the respective variables run in the main directory: 
```
./t2w_<variable>.sh
``` 
which will create `Datacard_<variable>.root`.

### Running the fits
You can run the fits and collect the output by running
```
./runFits.sh <variable>
```
After the condor jobs are done run 
```
./collectFits.sh <variable>
```
to produce the likelihood plots to be found in `./runFits_<variable>/asimov/scans`.

---
### Impacts
Go back to the main folder and run:
```
./runImpacts_first.sh <variable>
```
to perform the initial fit. When they are done, run:
```
./runImpacts_second.sh <variable>
```
This computes the impact for each nuisance parameter.
Finally run:
```
./runImpacts_third.sh <variable>
```
To get the impact plots in `./runFits_<variable>/impact`.

### Hesse
To compute the correlation matrices run in the main directory:
```
./runHesse.sh <variable>
```

After the script is done, execute>
```
cd ../Plots
python makeCorrMatrix.py --inputJson ./inputs_robustHesse.json --mode differential_<gen_variable> --input ../Combine/runFits_<variable>/hesse/robustHessefirstStep.root --output ../Combine/runFits_<variable>/hesse/Plots
python makeCorrMatrix.py --inputJson ./inputs_robustHesse.json --mode differential_<gen_variable> --input ../Combine/runFits_<variable>/hesse/robustHessefirstStep.root --output ../Combine/runFits_<variable>/hesse/Plots --doCov
```
The correlation and covariance matrices are then located in `../Combine/runFits_<variable>/hesse/Plots`.

