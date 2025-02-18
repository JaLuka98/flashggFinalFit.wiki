## Tree2WS

We describe the commands to convert the merged root NTuples from HiggsDNA into workspaces in this section.

### Data

```
mkdir ../input_output_2022
python3 trees2ws_data.py --inputConfig config_2022.py --inputTreeFile <path_to_allData_2022.root> --outputWSDir ../input_output_2022/
mv ../input_output_2022/ws/allData_2022.root ../input_output_2022/ws/allData.root # This might not be needed anymore in CMSSW_14_1_X branch
```
Replace `<path_to_allData_2022.root>` with the appropriate path to the completely merged root file (result of `prepare_output_file.py` from the HiggsDNA postprocessing steps.

### MC

Make sure that the pdfWeights are commented out in your `config_2022.py`, otherwise the memory fills up, which the script cannot deal with at the moment. No worries, we will add the yield variations due to the pdfWeights manually to the datacard later, computing them from the parquet files alone.

Execute
```
python3 faster_tree2ws.py <path_to_root_dir_of_HiggsDNA_output>
```
to run the tree2ws step for MC in parallel (might take a few minutes, but everything is done for you here).
Please give the path to the `root` directory, created as a result of using the [prepare_output_file.py](https://gitlab.cern.ch/HiggsDNA-project/HiggsDNA/-/blob/master/scripts/prepare_output_file.py?ref_type=heads) routine from HiggsDNA, as a command-line argument to the python script.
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
python3 RunBackgroundScripts.py --inputConfig config_2022.py --mode fTestParallel
```
You can check the plots in `outdir_earlyAnalysis` to see if they make sense.

## Signal

Run the following steps in succession to build the signal models.

```
python3 RunSignalScripts.py --inputConfig config_2022preEE.py --mode fTest --modeOpts "--doPlots"
python3 RunSignalScripts.py --inputConfig config_2022postEE.py --mode fTest --modeOpts "--doPlots"
```

```
python3 RunSignalScripts.py --inputConfig config_2022preEE.py --mode calcPhotonSyst
python3 RunSignalScripts.py --inputConfig config_2022postEE.py --mode calcPhotonSyst
```

Run the final step of the signal modelling itself:
```
python3 RunSignalScripts.py --inputConfig config_2022preEE.py --mode signalFit --modeOpts "--doPlots --beamspotWidthData 3.2 --beamspotWidthMC 3.732"
python3 RunSignalScripts.py --inputConfig config_2022postEE.py --mode signalFit --modeOpts "--doPlots --beamspotWidthData 3.5 --beamspotWidthMC 3.732"
```
Note that this might submit a lot of condor jobs (separately for process x category). You can avoid this by specifying `--groupSignalFitJobsByCat`, this will submit only process-inclusive job per category but this can take longer (obviously).

```
python3 RunPackager.py --cats auto --exts earlyAnalysis_2022preEE,earlyAnalysis_2022postEE --mergeYears --inputWSDir ../input_output_2022preEE/ws_signal/
```

### Signal resolution plots

Run 

```
python3 RunPlotter.py --procs all --cats <cat> --years 2022preEE,2022postEE --ext packaged --translateCats resolution_cats.json
```
for <cat> in {best_resolution,medium_resolution,worst_resolution,all} to obtain the plots for the paper. To the same but with `--plot-years-separate` for the note.

## Datacard

```
python3 RunYields.py --inputWSDirMap 2022preEE=../input_output_2022preEE/ws_signal,2022postEE=../input_output_2022postEE/ws_signal --cats auto --procs auto --doSystematics --batch local --ext earlyAnalysis --mergeYears --skipZeroes --systWeightScheme accEff
python3 makeDatacard.py --years 2022preEE,2022postEE --ext earlyAnalysis --prune --pruneThreshold 0.001 --doSystematics --doMCStatUncertainty --skipCOWCorr
```

For differentials, we recommend cleaning the datacard of large variations with
```
python3 cleanDatacard.py --datacard Datacard.txt --factor 1.5 --removeDoubleSided
```
This is **NOT RECOMMENDED** for the inclusive result.

## Combine

### Preparation

Start with
```
bash prepareTheDirectory.sh
```
to copy the models over.

Note that you might need to manually rename some paths in the datacard depending on the settings of the year 2022. In the current setup, this should not be necessary, but if fits do not run properly, consider the following:
- Add 2022 to the background shapes, should be: 2022_13TeV_bkgshape
- Uncapitalise Scales and Smearing nuisance parameters
- pdfindex_best_resolution_13TeV --> pdfindex_best_resolution_2022_13TeV (similar for other pdfindices)

Before converting the datacard to a workspace, insert the pdfWeights calculated from the merged parquet files, c.f. https://gitlab.cern.ch/HiggsDNA-project/HiggsDNA/-/tree/add_syst_helper?ref_type=heads.

Finally, convert the datacard into a workspace:

```
python3 RunText2Workspace.py --mode mu_fiducial --common_opts "-m 125.38 higgsMassRange=122,128" --batch local
```

### Performing the actual final fit

Note that we fix the Higgs mass to the best CMS value of 125.38. It is not floating in the fits. 

TODO: change the commands based on this. 

```
python3 RunFits.py --inputJson inputs_fixed_MH.json --mode mu_fiducial --batch condor
```

```
python3 CollectFits.py --inputJson inputs_fixed_MH.json --mode mu_fiducial
```

```
plot1DScan.py runFits_mu_fiducial/profile1D_syst_fixedMH_r.root --y-cut 20 --y-max 20 --output r_statsyst_fixedMH_blinded --POI r --translate ../Plots/pois_mu.json --main-label "Expected" --main-color 1 --others runFits_mu_fiducial/profile1D_statonly_fixedMH_r.root:"Stat only":2 --logo-sub "Work in Progress" --breakdown syst,stat
```

### Impacts

It is best to make the impacts in a separate directory to avoid polluting the `Combine` directory directly, so do `mkdir impacts` (or any other name that you deem suitable) and `cd` in there.

```
combineTool.py -M Impacts -d ../Datacard_mu_fiducial.root -m 125.38 --freezeParameters MH --doInitialFit --robustFit 1 -t -1 --setParameters r=1 --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2
```

```
combineTool.py -M Impacts -d ../Datacard_mu_fiducial.root -m 125.38 --freezeParameters MH --robustFit 1 --doFits -t -1 --setParameters r=1 --parallel 24 --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2
```

```
combineTool.py -M Impacts -d ../Datacard_mu_fiducial.root -m 125.38 -o impacts.json
python3 ../../Plots/correctImpacts.py --impactsJson impacts.json --frozenParam MH --dropBkgModelParams
plotImpacts.py -i impacts_corrected_dropBkgModelParams.json -o impacts
```

## Plotting and checks

There are some helpful scripts in the `Plots` directory. For example, to make the classical S+B plots, one can use

```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/Datacard_mu_fiducial.root --cats all --doZeroes --ext _2022 --translateCats cats.json
```

## Unblinding

The unblinding in HIG PAG proceeds in three stages, see https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsWG#Unblinding_Stages for more information.

### Stage 1

Stage 1 consists of unblinded impacts and Goodness-of-fit tests.

#### Unblinded impacts

To run the unblinded impacts, instead of fitting an Asimov dataset, one should fit to the data. We can proceed in a new directory with slightly changed commands to produce these impacts: `mkdir impacts_unblinded` and `cd impacts_unblinded`. Then, run:

```
combineTool.py -M Impacts -d ../Datacard_mu_fiducial.root -m 125.38 --freezeParameters MH --doInitialFit --robustFit 1 --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 --cminApproxPreFitTolerance 0.01 --setParameters r=1.15
combineTool.py -M Impacts -d ../Datacard_mu_fiducial.root -m 125.38 --freezeParameters MH --robustFit 1 --doFits --parallel 24 --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 --cminApproxPreFitTolerance 0.01 --stepSize 0.05 --setCrossingTolerance 0.00005 --setParameters r=1.158 --robustHesse 1
combineTool.py -M Impacts -d ../Datacard_mu_fiducial.root -m 125.38 --freezeParameters MH -o impacts.json
python3 ../../Plots/correctImpacts.py --impactsJson impacts.json --frozenParam MH --dropBkgModelParams
plotImpacts.py -i impacts_corrected_dropBkgModelParams.json -o impacts_unblinded --blind
```

Note that "unblinded" in this context means that the real data is used to generate the impacts but the POI still remains blinded at this stage, as indicated by `--blind` in the arguments to `plotImpacts.py`. We are careful and do not display the technically accessible POI at this stage.

If you want to also have the blue pulls (the "correct" CMS definition) on the plot, run the last command in Combine v9 (11_3_X).

#### Goodness-of-fit test (GOF)

Again, we create a new directory to avoid polluting the main directory. Do `mdkir gof` and `cd` in that bad boi.

Perform an initial fit to the unblinded data, but do not display the POI. However, the POI is left floating and the best-fit test statistic for the saturated model is computed.

```
combine -M GoodnessOfFit ../Datacard_mu_fiducial.root --algo saturated -m 125.38 --freezeParameters MH -n .goodnessOfFit_data
```

Then, run the toys from a background-only Asimov dataset.

```
combine ../Datacard_mu_fiducial.root --algo saturated -t 1000 -M GoodnessOfFit -m 125.38 --freezeParameters MH -s -1 --toysFrequentist -n .goodnessOfFit_toys
```

This can take a very long time for a complex model. You can also send the jobs to htcondor by calling `combineTool.py -M GoodnessOfFit ../Datacard_mu_fiducial.root --algo saturated -m 125.38 --freezeParameters MH -t 1000 -s -1 --job-mode condor --task-name gof_test -n .goodnessOfFit_toys`. Note that this somehow does not work properly at the moment and you have to manually edit the htcondor sh script by specifying something like

```
# Assuming each job handles 10 toys if the total number is 1000 and there are 100 jobs
toy_start=$(( $1 * 10 ))
toy_end=$(( $toy_start + 99 ))

combine ../Datacard_mu_fiducial.root --algo saturated -t 10 -M GoodnessOfFit -m 125.38 --freezeParameters MH -s $toy_start --toysFrequentist -n .goodnessOfFit_toys${1}
```

at the end and edit the queue number in the sub file.

You most likely do not worry about `RooSimultaneousOpt: number of channel masks must equal number of channels` during the fits.

Then, when all the fits are done, collect the toys to a JSON.

```
combineTool.py -M CollectGoodnessOfFit --input higgsCombine.goodnessOfFit_data.GoodnessOfFit.mH125.38.root higgsCombine.goodnessOfFit_toys* -m 125.38 -o gof.json
```

and plot them.

```
plotGof.py gof.json --statistic saturated --mass <xxx> -o inclusive_fiducial_gof
```

Fill in the dummy value of the mass of <xxx> manually from the JSON (second line), it does not always seem to be exactly 125.38 due to some numerical precision issues.

### Stage 2

Stage 2 consists of pre-fit b-only plots, but with unblinded signal window around the nominal Higgs boson mass.

You can produce a very simple plot like so.
```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/Datacard_mu_fiducial.root --cats all --doZeroes --ext 2022 --blindingRegion 125,125 --translateCats cats.json
```
Note how we unblind the signal region by setting the width of the `blindingRegion` to zero. **DO NOT** run with `--unblind` in Stage 2 of the unblinding as this performs a s+b-fit to the data, which you are not allowed to do now, that is reserved for stage 3.
This plot does not have any background uncertainty bands. If you want to plot them, too, you need to run toys.

To do this, run
```
python3 makeToys.py --inputWSFile ../Combine/Datacard_mu_fiducial.root --ext 2022 --nToys 1000 --POIs r --batch condor --queue workday
```
You might need to adjust the condor script slightly as it might not work out of the box and then submit manually.

Then, you can create the plots with bands:
```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/Datacard_mu_fiducial.root --cats all --doZeroes --ext 2022 --blindingRegion 125,125 --translateCats cats.json --doBands --doToyVeto --saveToyYields
```

Once the ToyYields have been saved, you can save time and just load them from disk because you specified to save them earlier:
```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/Datacard_mu_fiducial.root --cats all --doZeroes --ext 2022 --blindingRegion 125,125 --translateCats cats.json --doBands --doToyVeto --loadToyYields ./SplusBModels2022/toyYields_CMS_hgg_mass.pkl
```

### Stage 3

#### Extracting the observed best-fit POI

In this substep, we want to produce a likelihood scan showing the best-fit POI both for stat-only and stat+syst. Special care is needed when performing stat-only fits to observed data: You want the likelihood to have the minimum at the same point, so you have the extract the best-fit nuisances (which are not necessarily one unlike in the Asimov fit) and save them to a snapshot. This snapshot is loaded and in a second fit, the constrained nuisances are completely frozen to these best fit values, reducing the uncertainty (stat-only or "unconstrained nuisances only) result.

```
combine -M MultiDimFit Datacard_mu_fiducial.root -m 125.38 -n .observed_scan.with_syst --cminDefaultMinimizerStrategy=0 --algo grid --points 200 --rMin 0.7 --rMax 1.6 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 -P r --saveFitResult --freezeParameters MH --floatOtherPOIs 1 --saveWorkspace --saveSpecifiedIndex pdfindex_best_resolution_2022_13TeV,pdfindex_medium_resolution_2022_13TeV,pdfindex_worst_resolution_2022_13TeV --cminApproxPreFitTolerance 0.01

combine -M MultiDimFit higgsCombine.observed_scan.with_syst.MultiDimFit.mH125.38.root -m 125.38 -n .observed_scan.with_syst.statonly --cminDefaultMinimizerStrategy=0 --algo grid --points 200 --rMin 0.7 --rMax 1.6 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 -P r --saveFitResult --freezeParameters MH,allConstrainedNuisances --floatOtherPOIs 1 --snapshotName "MultiDimFit" -w w --cminApproxPreFitTolerance 0.01

plot1DScan.py higgsCombine.observed_scan.with_syst.MultiDimFit.mH125.38.root --others higgsCombine.observed_scan.with_syst.statonly.MultiDimFit.mH125.38.root:"Stat-only":2 -o r_statsyst_fixedMH_observed --POI r --breakdown syst,stat
```

#### Plot the fiducial scan

Due to some instabilities, some manual tuning might be needed to achieve a smooth likelihood scan for the paper. For the paper HIG-23-014, the following is proven to work well. In the `Plots` directory, run:

```
combine -M MultiDimFit ../Combine/Datacard_mu_fiducial.root -m 125.38 -n .observed_scan.with_syst --cminDefaultMinimizerStrategy=0 --algo grid --points 200 --rMin 0.8 --rMax 1.5 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 -P r --saveFitResult --freezeParameters MH --floatOtherPOIs 1 --saveWorkspace --saveSpecifiedIndex pdfindex_best_resolution_2022_13TeV,pdfindex_medium_resolution_2022_13TeV,pdfindex_worst_resolution_2022_13TeV

combine -M MultiDimFit ../Combine/higgsCombine.observed_scan.with_syst.MultiDimFit.mH125.38.root -m 125.38 -n .observed_scan.with_syst.statonly --cminDefaultMinimizerStrategy=0 --algo grid --points 200 --rMin 0.6 --rMax 1.5 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 -P r --saveFitResult --freezeParameters MH,allConstrainedNuisances --floatOtherPOIs 1 --snapshotName "MultiDimFit" -w w
```

Then run

```
python3 plot_fiducial_scan.py
```

#### S+B unblinded plots

Unblinded with toys (bands) and s+b fit:

Make new toys:
```
python3 makeToys.py --inputWSFile ../Combine/runFits_mu_fiducial/higgsCombine_bestfit_syst_obs_r.MultiDimFit.mH125.38.root --loadSnapshot MultiDimFit --ext 2022_obs --nToys 1000 --POIs r --batch condor --queue workday
```
Note: For this, you have to point to a postfit input ws file that you can either generate with the commands above for the unblinded POI or by running the best-fit point with finalfits commands: `python3 RunFits.py --inputJson inputs_bestfit.json --mode mu_fiducial --doObserved --batch condor`

To plot without bands but with postfit, run:

```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/runFits_mu_fiducial/higgsCombine_bestfit_syst_obs_r.MultiDimFit.mH125.38.root --loadSnapshot MultiDimFit --ext 2022_obs --cats all --doZeroes --ext 2022_obs --unblind --translateCats cats.json
```

To plot with bands, run:

```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/runFits_mu_fiducial/higgsCombine_bestfit_syst_obs_r.MultiDimFit.mH125.38.root --loadSnapshot MultiDimFit --ext 2022_obs --cats all --doZeroes --ext 2022_obs --unblind --translateCats cats.json --doBands --doToyVeto --saveToyYields --doSumCategories --doCatWeights --saveWeights
```

Then, you can just load the saved yields whenever you want to do it again (see instructions in step 2):

```
python3 makeSplusBModelPlot.py --inputWSFile ../Combine/runFits_mu_fiducial/higgsCombine_bestfit_syst_obs_r.MultiDimFit.mH125.38.root --loadSnapshot MultiDimFit --ext 2022_obs --cats all --doZeroes --ext 2022_obs --unblind --translateCats cats.json --doBands --doToyVeto --doSumCategories --doCatWeights --loadToyYields ./SplusBModels2022_obs/toyYields_CMS_hgg_mass.pkl --POI r
```

-----------
Outdated
-----------
Finally, you can plot the stat+syst vs the statonly scan also for the fit to the observed data:
```
plot1DScan.py runFits_mu_fiducial/profile1D_syst_fixedMH_obs_r.root --y-cut 15 --y-max 15 --output r_statsyst_obs --POI r --translate ../Plots/pois_mu.json --main-label "Observed (stat+syst)" --main-color 1 --others runFits_mu_fiducial/profile1D_statonly_fixedMH_obs_r.root:"Stat only":2 --logo-sub "Internal"
```