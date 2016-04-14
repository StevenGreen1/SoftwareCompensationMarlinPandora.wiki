# Version 3 Results #
The code now includes the scripts used for making the weights for software compensation.  This consists of a processor to read out the relevant information and a root macro for performing a TMinuit fit to this data.

The data used for the weight training is 10,000 x Kaon0L and Neutron samples.  The energies used in training are 10, 20, 30, 40, 50, 60, 70, 80, 90 and 100 GeV.

The software compensation is applied to all clusters (charged and neutral) at the clustering stage, but not at the final PFO stage.  Isolated hits are included in the calculation.  

The jet energy resolutions are being processed now.  Again, no hadronic energy truncation is applied and there is a 100ns timing cut applied to the samples.  The calibration constants used here were determined with PandoraSettingsDefault with the clean clusters and scale hot hadrons energy correction plugins. 

***

BUG IN CODE:
There is a bug in the RegisterHitsForSC which means that small clusters which exist in the current cluster list, but don't get formed into PFOs are used in the training to get the weights for software compensation.  Apparently this is a small fraction though so will see results now and correct later.

***

BUG IN STEERING:
Threshold cuts in ILDCaloDigi were set to wrong values.  Am retraining and then rerunning now.

| Jet Energy / GeV | Optimisation Studies JER | Default | Default NoECorr | Default SoftComp | Default SoftComp > 10GeV | With Cell Truncation and ECorr |
| --- | --- | --- | --- | --- | --- | --- |
| 91 | 3.80701+-0.0489246 | 3.69884+-0.0475344 | 4.08589+-0.0525085 | 3.96845+-0.0509993 | 4.01182+-0.0515566 | 3.68144+-0.0473109 |
| 200 | 3.07541+-0.0394186 | 3.14968+-0.0403706 | 3.35719+-0.0430302 | 3.223+-0.0413104 | 3.20374+-0.0410635 | 2.90164+-0.0371913 |
| 360 | 3.07959+-0.039414 | 3.239+-0.0412553 | 3.32745+-0.0423818 | 3.01499+-0.038402 | 2.97186+-0.0378527 | 2.8942+-0.036836 |
| 500 | 3.1967+-0.0408469 | 3.41073+-0.0442355 | 3.44277+-0.0441853 | 3.01444+-0.0385171 | 2.99863+-0.0383151 | 2.9751+-0.0381957 |

| Jet Energy / GeV | PerfectPFA | PerfectPFA NoECorr | PerfectPFA SoftComp | PerfectPFA SoftComp > 10GeV |
| --- | --- | --- | --- | --- | 
| 91 | 3.07158+-0.039847 | 3.16385+-0.0408588 | 3.2071+-0.041473 | 3.18361+-0.0414173 |
| 200 | 2.37865+-0.0304879 | 2.42853+-0.0311273 | 2.38582+-0.0305799 | 2.38739+-0.0306001 |
| 360 | 2.16663+-0.0275965 | 2.19513+-0.0279595 | 2.07106+-0.0263791 | 2.06769+-0.0263362 |
| 500 | 2.16705+-0.0276896 | 2.18558+-0.0279263 | 1.93305+-0.0246996 | 1.92116+-0.0245476 |