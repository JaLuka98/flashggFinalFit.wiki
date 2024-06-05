In order to run the statistical analysis of the differential cross sections for HIG-23-014 proceed as follows starting from the HiggsDNA output. Currently, we have to treat every variable separately cause we lack a proper automatization script. Latter is in development.

## Tree2WS

We describe the commands to convert the merged root NTuples from HiggsDNA into workspaces in this section. Each step has to be run for every variable `<variable>`.

### Data

```bash
mkdir ../input_output_data_<variable>_2022

python trees2ws_data.py --inputConfig config/config_2022_<variable>.py --inputTreeFile <path_to_allData_2022.root> --outputWSDir ../input_output_data_<variable>_2022/

mv ../input_output_data_<variable>_2022/ws/allData_2022.root ../input_output_data_<variable>_2022/ws/allData.root
```
Replace `<path_to_allData_2022.root>` with the appropriate path to the completely merged root file (result of `prepare_output_file.py` from the HiggsDNA postprocessing steps).

### MC

Execute
```bash
python faster_tree2ws_condor.py <variable> <path_to_root_dir_of_HiggsDNA_output>
```
to run the tree2ws step for MC in parallel (might take a few minutes, but everything is done for you here).
Please give the path to the `root` directory, created as a result of using the [prepare_output_file.py](https://gitlab.cern.ch/HiggsDNA-project/HiggsDNA/-/blob/master/scripts/prepare_output_file.py?ref_type=heads) routine from HiggsDNA, as a command-line argument to the python script.
Note that the path **must** contain the trailing slash.

Now, we also prepare the input_output directories by executing
```bash
bash cp_ws_to_signal_dir.sh ../input_output_<variable>_2022preEE/
bash cp_ws_to_signal_dir.sh ../input_output_<variable>_2022postEE/
```
This puts the workspaces (three per gen-level bin per process per Higgs boson mass) into one single `ws_signal` directory in `../input_output_<variable>_2022<era>/`.

## Background

NB: Please do not forget that the Background step is not fully pythonised yet, so you have to `make` before you can use it.

Run the background fTests to determine the set of functions that enter the envelope (plus the nominal best fit) on the data sidebands using
```bash
python RunBackgroundScripts.py --inputConfig config/config_2022_<variable>.py --mode fTestParallel
```
You can check the plots in `outdir_earlyAnalysis_<variable>` to see if they make sense.

## Signal

Run the following steps in succession to build the signal models.

```bash
python RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode fTest --modeOpts "--doPlots"
python RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode fTest --modeOpts "--doPlots"
```

```bash
python RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode calcPhotonSyst
python RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode calcPhotonSyst
```

Run the final step of the signal modelling itself:
```bash
python RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode signalFit --modeOpts "--doPlots"
python RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode signalFit --modeOpts "--doPlots"
```
Note that this might submit a lot of condor jobs (separately for process x category). You can avoid this by specifying `--groupSignalFitJobsByCat`, this will submit only process-inclusive job per category but this can take longer (obviously).

```bash
python RunPackager.py --cats auto --exts earlyAnalysis_<variable>_2022preEE,earlyAnalysis_<variable>_2022postEE --mergeYears --inputWSDir ../input_output_<variable>_2022preEE/ws_signal/ --outputExt packaged_<variable>
```

## Datacard

```bash
python RunYields.py --inputWSDirMap 2022preEE=../input_output_<variable>_2022preEE/ws_signal,2022postEE=../input_output_<variable>_2022postEE/ws_signal --cats auto --procs auto --doSystematics --batch local --ext earlyAnalysis_<variable> --sigModelWSDir ./Models_<variable>/signal --sigModelExt packaged_<variable> --bkgModelWSDir ./Models_<variable>/background --mergeYears --skipZeroes --ignore-warnings
python makeDatacard.py --years 2022preEE,2022postEE --ext earlyAnalysis_<variable> --prune --pruneThreshold 0.001 --doSystematics --doMCStatUncertainty --output Datacard_<variable>
```

Note, run `--ignore-warnings` only in case of sparse bins with no out-of-fiducial phase space events.

Some of the nuisances (in particular the shape nuisances) can be heavily one-sided. In these cases, the nuisance in that bin has to be symmetrized in order to avoid problems with the fit. For that, call:

```bash
python cleanDatacard.py -d Datacard_<variable>.txt -f 10000 --symmetrizeNuisance CMS_hgg_SigmaEOverEShift,CMS_hgg_scale_0_shape,CMS_hgg_scale_1_shape,CMS_hgg_scale_3_shape

mv Datacard_<variable>.txt Datacard_<variable>_unsymmetrized.txt
mv Datacard_<variable>_cleaned.txt Datacard_<variable>.txt
```

## Combine

### Preparation

Start with
```bash
bash prepareTheDirectory.sh <variable>
```
to copy the models over.

### Creating the workspace
Note that variations of nuisances in bins with less than 100 events have been deactivated during the production of the datacard.
To create the workspace for the respective variables run in the main directory: 

```bash
python RunText2Workspace.py --mode differential_<gen_variable> --common_opts "-m 125.38 higgsMassRange=122,128" --batch local --ext <variable>
```

which will create `Datacard_<variable>.root`.

### Running the fits
You can run the fits and collect the output by running
```bash
./runFits.sh <variable>
```
After the condor jobs are done run 
```bash
./collectFits.sh <variable>
```
to produce the likelihood plots to be found in `./runFits_<variable>/asimov/scans`.

---
### Impacts
Go back to the main folder and run:
```bash
./runImpacts_first.sh <variable>
```
to perform the initial fit. When they are done, run:
```bash
./runImpacts_second.sh <variable>
```
This computes the impact for each nuisance parameter.
Finally run:
```bash
./runImpacts_third.sh <variable>
```
To get the impact plots in `./runFits_<variable>/impact`.

### Hesse
To compute the correlation matrices run in the main directory:
```bash
./runHesse.sh <variable>
```

After the script is done, execute:
```bash
cd ../Plots
python makeCorrMatrix.py --inputJson ./inputs_robustHesse.json --mode differential_<gen_variable> --input ../Combine/runFits_<variable>/hesse/robustHessefirstStep.root --output ../Combine/runFits_<variable>/hesse/Plots
python makeCorrMatrix.py --inputJson ./inputs_robustHesse.json --mode differential_<gen_variable> --input ../Combine/runFits_<variable>/hesse/robustHessefirstStep.root --output ../Combine/runFits_<variable>/hesse/Plots --doCov
```
The correlation and covariance matrices are then located in `../Combine/runFits_<variable>/hesse/Plots`.

---

## Unblinding

The unblinding in HIG PAG proceeds in three stages, see https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsWG#Unblinding_Stages for more information.

### Stage 1

Stage 1 consists of unblinded impacts and Goodness-of-fit tests.

#### Unblinded impacts

To run the unblinded impacts, instead of fitting an Asimov dataset, one should fit to the data. We can proceed in a new directory with slightly changed commands to produce these impacts: `mkdir impacts_unblinded` and `cd impacts_unblinded`. Then, run:


```bash
./runImpacts_unblinded_first.sh <variable>
```
to perform the initial fit. When they are done, run:
```bash
./runImpacts_unblinded_second.sh <variable>
```
This computes the impact for each nuisance parameter.
Finally run:
```bash
./runImpacts_unblinded_third.sh <variable>
```
To get the impact plots in `./runFits_<variable>/impact_unblinded`.

```bash
python ../../Plots/correctImpacts.py --impactsJson impacts.json --frozenParam MH --dropBkgModelParams
plotImpacts.py -i impacts_corrected_dropBkgModelParams.json -o impacts_unblinded --blind
```

Note that "unblinded" in this context means that the real data is used to generate the impacts but the POI still remains blinded at this stage, as indicated by `--blind` in the arguments to `plotImpacts.py`. We are careful and do not display the technically accessible POI at this stage.

If you want to also have the blue pulls (the "correct" CMS definition) on the plot, run the last command in Combine v9 (11_3_X).

#### Goodness-of-fit test (GOF)

Again, we create a new directory to avoid polluting the main directory. Do `mdkir gof` and `cd` in that bad boi.

Perform an initial fit to the unblinded data, but do not display the POI. However, the POI is left floating and the best-fit test statistic for the saturated model is computed.

```bash
combine -M GoodnessOfFit ../Datacard_mu_fiducial.root --algo saturated -m 125.38 --freezeParameters MH -n .goodnessOfFit_data
```

Then, run the toys from a background-only Asimov dataset.

```bash
combine ../Datacard_mu_fiducial.root --algo saturated -t 1000 -M GoodnessOfFit -m 125.38 --freezeParameters MH -s -1 --toysFrequentist -n .goodnessOfFit_toys
```

This can take a very long time for a complex model. You can also send the jobs to htcondor by calling `combineTool.py -M GoodnessOfFit ../Datacard_mu_fiducial.root --algo saturated -m 125.38 --freezeParameters MH -t 1000 -s -1 --job-mode condor --task-name gof_test -n .goodnessOfFit_toys`. Note that this somehow does not work properly at the moment and you have to manually edit the htcondor sh script by specifying something like

```bash
# Assuming each job handles 10 toys if the total number is 1000 and there are 100 jobs
toy_start=$(( $1 * 10 ))
toy_end=$(( $toy_start + 99 ))

combine ../Datacard_mu_fiducial.root --algo saturated -t 10 -M GoodnessOfFit -m 125.38 --freezeParameters MH -s $toy_start --toysFrequentist -n .goodnessOfFit_toys${1}
```

at the end and edit the queue number in the sub file.

You most likely do not worry about `RooSimultaneousOpt: number of channel masks must equal number of channels` during the fits.

Then, when all the fits are done, collect the toys to a JSON.

```bash
combineTool.py -M CollectGoodnessOfFit --input higgsCombine.goodnessOfFit_data.GoodnessOfFit.mH125.38.root higgsCombine.goodnessOfFit_toys* -m 125.38 -o gof.json
```

and plot them.

```bash
plotGof.py gof.json --statistic saturated --mass <xxx> -o inclusive_fiducial_gof
```

Fill in the dummy value of the mass of <xxx> manually from the JSON (second line), it does not always seem to be exactly 125.38 due to some numerical precision issues.