# How can I create the classical Hgg signal modelling plots?

You can create plots like [this](https://cds.cern.ch/record/2825355/files/Figure_004-a.png) by executing

```
python RunPlotter.py --procs all --cats <cats> --years <list of years, comma separated> --ext packaged
```

in the Signal directory, where <cats> is a valid category or `all`. You can also make the plot for different processes if needed. Include the flag `--plot-years-separate` if you want to also display the individual years, if more than one.

# How can I check the best-fit Higgs boson mass and the uncertainty when floating it in the fit?

```
combine --floatOtherPOIs 1 -P MH --saveInactivePOI 1 --saveWorkspace --saveSpecifiedNuis all --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 -M MultiDimFit -m 125.38 -d ../Datacard_mu_fiducial.root -n _bestfit_observed_mH_floating_grid --algo grid --points 25 --setParameterRanges MH=124,128 --robustFit 1
```
Then, you can plot the one-dimensional scan of 
```
plot1DScan.py higgsCombine_bestfit_observed_mH_floating_grid.MultiDimFit.mH125.38.root --POI MH
```

## Great, and how do I do that per category?

You can use the so-called channel masking feature.
```
python RunText2Workspace.py --mode mu_fiducial --common_opts "-m 125.38 higgsMassRange=122,128 --channel-masks" --batch local
```
This creates appropriate masks in the output ws. If you turn on high verbosity, you can actually see it in the printout:
```
[#1] INFO:ObjectHandling -- RooWorkspace::import(w) using existing copy of RooRealVar::mask_best_resolution for import of RooSimultaneousOpt::model_s
[#1] INFO:ObjectHandling -- RooWorkspace::import(w) using existing copy of RooRealVar::mask_medium_resolution for import of RooSimultaneousOpt::model_s
[#1] INFO:ObjectHandling -- RooWorkspace::import(w) using existing copy of RooRealVar::mask_worst_resolution for import of RooSimultaneousOpt::model_s
```
Then, you can perform the same fits as above but pass the appropriate channel masks with `--setParameters mask_XXX=1` (=1 means channel is turned OFF, 0 is the default).



We also tried `combine -M ChannelCompatibilityCheck ../Datacard_mu_fiducial.root -m 125.38 -n HggCompatCheck` but that is not working yet...