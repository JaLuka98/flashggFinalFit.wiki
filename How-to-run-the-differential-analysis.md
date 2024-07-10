In order to run the statistical analysis of the differential cross sections for HIG-23-014 proceed as follows starting from the HiggsDNA output. Currently, we have to treat every variable separately cause we lack a proper automatization script. Latter is in development.

## Tree2WS

We describe the commands to convert the merged root NTuples from HiggsDNA into workspaces in this section. Each step has to be run for every variable `<variable>`. For the transverse momentum choose `PTH`, for rapidity `rapidity` and for the number of associated jets choose `Njets2p5`.

### Data

```bash
mkdir ../input_output_data_<variable>_2022

python3 trees2ws_data.py --inputConfig config/config_2022_<variable>.py --inputTreeFile <path_to_allData_2022.root> --outputWSDir ../input_output_data_<variable>_2022/

mv ../input_output_data_<variable>_2022/ws/allData_2022.root ../input_output_data_<variable>_2022/ws/allData.root
```
Replace `<path_to_allData_2022.root>` with the appropriate path to the completely merged root file (result of `prepare_output_file.py` from the HiggsDNA postprocessing steps).

### MC

Execute
```bash
python3 faster_tree2ws_condor.py <variable> <path_to_root_dir_of_HiggsDNA_output>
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
python3 RunBackgroundScripts.py --inputConfig config/config_2022_<variable>.py --mode fTestParallel
```
You can check the plots in `outdir_earlyAnalysis_<variable>` to see if they make sense.

## Signal

Run the following steps in succession to build the signal models.

```bash
python3 RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode fTest --modeOpts "--doPlots"
python3 RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode fTest --modeOpts "--doPlots"
```

```bash
python3 RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode calcPhotonSyst
python3 RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode calcPhotonSyst
```

Run the final step of the signal modelling itself:
```bash
python3 RunSignalScripts.py --inputConfig config/config_2022preEE_<variable>.py --mode signalFit --modeOpts "--doPlots --beamspotWidthData 3.2 --beamspotWidthMC 3.732"
python3 RunSignalScripts.py --inputConfig config/config_2022postEE_<variable>.py --mode signalFit --modeOpts "--doPlots --beamspotWidthData 3.5 --beamspotWidthMC 3.732"
```
Note that this might submit a lot of condor jobs (separately for process x category). You can avoid this by specifying `--groupSignalFitJobsByCat`, this will submit only process-inclusive job per category but this can take longer (obviously).

```bash
python3 RunPackager.py --cats auto --exts earlyAnalysis_<variable>_2022preEE,earlyAnalysis_<variable>_2022postEE --mergeYears --inputWSDir ../input_output_<variable>_2022preEE/ws_signal/ --outputExt packaged_<variable>
```

Now, the signal model can be plotted in the individual categories. One can choose between plotting the years separately (`--plot-years-separate`) or merging all years together. In order to make the plots presentable, one might choose an appropriate translate JSON file (`--translateCats <path/to/translate.json>`).

To plot all categories merged in one plot:

```bash
python3 RunPlotter.py --plot-years-separate --translateCats ../Plots/cats.json --procs all --cats all --years 2022preEE,2022postEE --ext packaged_<variable>
```

To plot individual categories (separate `cat0`, `cat1` and `cat2` with commas):

```bash
python3 RunPlotter.py --plot-years-separate --translateCats ../Plots/cats.json --procs all --cats <catName>=<catName_cat0>,<catName_cat1>,<catName_cat2> --years 2022preEE,2022postEE --ext packaged_<variable>
```

## Datacard

```bash
python3 RunYields.py --inputWSDirMap 2022preEE=../input_output_<variable>_2022preEE/ws_signal,2022postEE=../input_output_<variable>_2022postEE/ws_signal --cats auto --procs auto --doSystematics --batch local --ext earlyAnalysis_<variable> --sigModelWSDir ./Models_<variable>/signal --sigModelExt packaged_<variable> --bkgModelWSDir ./Models_<variable>/background --mergeYears --skipZeroes --ignore-warnings
python3 makeDatacard.py --years 2022preEE,2022postEE --ext earlyAnalysis_<variable> --prune --pruneThreshold 0.001 --doSystematics --doMCStatUncertainty --output Datacard_<variable>
```

Note, run `--ignore-warnings` only in case of sparse bins with no out-of-fiducial phase space events.

Some of the nuisances (in particular the shape nuisances) can be heavily one-sided. In these cases, the nuisance in that bin has to be symmetrized in order to avoid problems with the fit. For that, call:

```bash
python3 cleanDatacard.py -d Datacard_<variable>.txt -f 10000 --symmetrizeNuisance CMS_hgg_SigmaEOverEShift,CMS_hgg_scale_0_shape,CMS_hgg_scale_1_shape,CMS_hgg_scale_3_shape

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
python3 RunText2Workspace.py --mode <variable> --common_opts "-m 125.38 higgsMassRange=122,128" --batch local --ext <variable>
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

### Correlation and covariance matrices
To compute the correlation and the covariance matrices run in the main directory:
```bash
./runCorrCov.sh <variable>
```

After the script is done, execute:
```bash
cd ../Plots
python3 makeCorrMatrix.py --inputJson ./inputs_robustHesse.json --mode <variable> --input ../Combine/runFits_<variable>/hesse/robustHessefirstStep.root --output ../Combine/runFits_<variable>/hesse/Plots
python3 makeCorrMatrix.py --inputJson ./inputs_robustHesse.json --mode <variable> --input ../Combine/runFits_<variable>/hesse/robustHessefirstStep.root --output ../Combine/runFits_<variable>/hesse/Plots --doCov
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
python3 ../../Plots/correctImpacts.py --impactsJson impacts.json --frozenParam MH --dropBkgModelParams
plotImpacts.py -i impacts_corrected_dropBkgModelParams.json -o impacts_unblinded --blind
```

Note that "unblinded" in this context means that the real data is used to generate the impacts but the POI still remains blinded at this stage, as indicated by `--blind` in the arguments to `plotImpacts.py`. We are careful and do not display the technically accessible POI at this stage.

If you want to also have the blue pulls (the "correct" CMS definition) on the plot, run the last command in Combine v9 (11_3_X).

#### Goodness-of-fit test (GOF)

To produce the Goodness-of-fit test (GOF) of a variable, simply execute in the `Combine` directory:

```bash
./runGOF_first.sh <variable>
```

This creates a new directory in the `runFits_<variable>` folder and performs an initial fit to unblinded data, but do not display the POI. However, the POI is left floating and the best-fit test statistic for the saturated model is computed.

After this first step is completed, run the toys from a background-only Asimov dataset by running:

```bash
./runGOF_second.sh <variable>
```

You most likely do not worry about `RooSimultaneousOpt: number of channel masks must equal number of channels` during the fits.

This command launches the production of 10000 (1000 jobs a 10 toys) toys via HTCondor. Check frequently with `condor_q` the status of the computation. When all toys are computed, run

```bash
./runGOF_third.sh <variable>
```

to produce the final plot. It will be located in `./runFits_<variable>/gof/differential_<variable>_gof.pdf`.

### Stage 2

Stage 2 consists of pre-fit b-only plots, but with unblinded signal window around the nominal Higgs boson mass.

To produce the S plus B plot with bands, we have to run toys. To do that, run in the `./Combine` folder:

```bash
./runStage2_first.sh <variable>
```

As soon as everything is done, execute:

```bash
./runStage2_second.sh <variable>
```

which will produce the pre-fit plots with the uncertainty bands.

### Stage 3

#### Extracting the observed best-fit POI
In this substep, we want to produce a likelihood scan showing the best-fit POI both for stat-only and stat+syst. Special care is needed when performing stat-only fits to observed data: You want the likelihood to have the minimum at the same point, so you have the extract the best-fit nuisances (which are not necessarily one unlike in the Asimov fit) and save them to a snapshot. This snapshot is loaded and in a second fit, the constrained nuisances are completely frozen to these best fit values, reducing the uncertainty (stat-only or "unconstrained nuisances only) result.

This task is split in two scripts. First launch in the `./Combine` folder:

```bash
./runFits_unblinded_first.sh <variable>
```

to extract the best-fit nuisances and save them in a snapshot. Then, to do the second fit run:

```bash
./runFits_unblinded_second.sh <variable>
```

Finally, for the plots:

```bash
./runFits_unblinded_third.sh <variable>
```

The plots can be found in `./runFits_<variable>/unblinded/<reco_bin>_statsyst_fixedMH_observed.pdf` for all RECO bins.

Finally, we can compute the post-fit S plus B plots after we ran the unblinded POIs. To do that, execute:

```bash
./runSPlusBStage3_first.sh <variable>
```

to run the toys. This step can take a while, as for each POI 1000 toys are launched via HTCondor. 

Finally, the plotting step is done with

```bash
./runSPlusBStage3_second.sh <variable>
```

To extract the p-value to compare against the Standard Model run:

```bash
./runPValues.sh <variable>
```

Finally, to get the unblinded correlation and covariance matrices, run:

```bash
./runCorrCov_unblinded.sh <variable>
```
