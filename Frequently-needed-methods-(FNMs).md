```
combine --floatOtherPOIs 1 -P MH --saveInactivePOI 1 --saveWorkspace --saveSpecifiedNuis all --cminDefaultMinimizerStrategy 0 --X-rtd MINIMIZER_freezeDisassociatedParams --X-rtd MINIMIZER_multiMin_hideConstants --X-rtd MINIMIZER_multiMin_maskConstraints --X-rtd MINIMIZER_multiMin_maskChannels=2 -M MultiDimFit -m 125.38 -d ../Datacard_mu_fiducial.root -n _bestfit_observed_mH_floating_grid --algo grid --points 25 --setParameterRanges MH=124,128 --robustFit 1
```
Then, you can plot the one-dimensional scan of 
```
plot1DScan.py higgsCombine_bestfit_observed_mH_floating_grid.MultiDimFit.mH125.38.root --POI MH
```