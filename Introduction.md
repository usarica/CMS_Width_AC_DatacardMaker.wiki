This is a repository to be able to acquire histograms and unbinned data from a set of files, define up to 3 binning quantities, and finally produce ROOT files with embedded RooWorkspaces.
It is designed to make sure on-shell anomalous coupling analyses can be done together with width + AC constraints.

When constructing the model, the first step of creating the data cards in this workflow is to create text files to specify the processes, and the systematics associated with them.
Based on the process name and systematic types, the histograms should be put at a desired location. The histogram names and file names need to follow a certain convention.
This step is described in Section [Creating input text files](Creating-input-text-files).

After writing the input text files and creating the files that contain the histograms, the script `makeWidthDatacards.py` can be used to run to collect them and convert them into a RooWorkspace.
Then, one needs to run `text2workspace.py` script provided by the Higgs Combination tool. The model to use with this script would be `SpinZeroStructure.py::multiSignalSpinZeroHiggs`.
Both steps are described in Section [Creating datacards and workspaces](Creating-datacards-and-workspaces).

Once all steps are done, one can do variations of this command to run the likelihood scans:
```
# fai scan
combine  -t -1 --points 101 -n myfaiscan \
  -m 125 --redefineSignalPOIs=CMS_zz4l_fai1 --freezeParameters=GGsm,kbkg_VBF --setParameterRanges CMS_zz4l_fai1=0,1 \
  -M MultiDimFit myws.root --algo=grid --X-rtd OPTIMIZE_BOUNDS=0 --X-rtd TMCSO_AdaptivePseudoAsimov=0 --alignEdges=1 --saveNLL \
  --saveSpecifiedNuis=all --saveSpecifiedFunc=R,RV,RF,R_13TeV,RV_13TeV,RF_13TeV -v 3

# GGsm scan (--freezeParameters=MH present only for SM-like on-shell data cards)
combine  -t -1 --points 101 -n myfaiGGsmscan \
  -m 125 --redefineSignalPOIs=GGsm --freezeParameters=CMS_zz4l_fai1,kbkg_VBF,MH --setParameterRanges GGsm=0,20:CMS_zz4l_fai1=0,1 \
  -M MultiDimFit myws.root --algo=grid --X-rtd OPTIMIZE_BOUNDS=0 --X-rtd TMCSO_AdaptivePseudoAsimov=0 --alignEdges=1 --saveNLL \
  --saveSpecifiedNuis=all --saveSpecifiedFunc=R,RV,RF,R_13TeV,RV_13TeV,RF_13TeV -v 3

# fai-GGsm scan
combine  -t -1 --points 101 -n myfaiGGsmscan \
  -m 125 --redefineSignalPOIs=GGsm,CMS_zz4l_fai1 --freezeParameters=kbkg_VBF  --setParameterRanges GGsm=0,20:CMS_zz4l_fai1=0,1 \
  -M MultiDimFit myws.root --algo=grid --X-rtd OPTIMIZE_BOUNDS=0 --X-rtd TMCSO_AdaptivePseudoAsimov=0 --alignEdges=1 --saveNLL \
  --saveSpecifiedNuis=all --saveSpecifiedFunc=R,RV,RF,R_13TeV,RV_13TeV,RF_13TeV -v 3
```

Good luck!
