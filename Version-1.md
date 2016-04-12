# Version 1 of the Code Results #
These jet energy resolutions were made with software compensation applied to charged hadrons at the reclustering stage only.  There are no other energy correction plugins applied to the NoSC stage i.e. no scale hot hadrons or clean clusters.


| Jet Energy / GeV | PandoraSettingsDefault NoSC | PandoraSettingsDefault SC | PandoraSettingsPerfectPFA NoSC | PandoraSettingsPerfectPFA SC |
| --- | --- | --- | --- | --- |
| 91 | 4.17968 +- 0.0537137 | 4.16926 +- 0.0535799 | 3.14312 +- 0.0403927 | 3.1424 +- 0.0404328 | 
| 200 | 3.38133 +- 0.0433397 | 3.31243 +- 0.0424566 | 2.25801 +- 0.0289417 | 2.26185 +- 0.0289909 | 
| 360 | 3.41194 +- 0.043458 | 3.10779 +- 0.039584 | 2.00959 +- 0.025593 | 2.00356 +- 0.0255194 | 
| 500 | 3.50582 +- 0.0447957 | 3.19332 +- 0.0408027 | 1.97017 +- 0.025174 | 1.97172 +- 0.0251937 | 

There numbers had incorrect calibration constants applied.  Am rerunning jets again.

***

The reference JER made for the validation of MarlinPandora for ilcsoft_v01_17_08 are:

| Jet Energy / GeV | Default | Perfect Photon | Perfect NHad | PerfectPFA |
| --- | --- | --- | --- | --- |
| 91 | 3.76878 | 3.72728 | 3.48386 | 2.95506 |
| 200 | 2.97645 | 2.91795 | 2.49532 | 2.05373 |
| 360 | 2.87917 | 2.76730 | 2.15843 | 1.74811 |
| 500 | 3.01961 | 2.82920 | 2.16323 | 1.66852 |
