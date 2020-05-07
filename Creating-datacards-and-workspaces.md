In order to create the data cards, one would need to start by using the `test/makeWidthDatacards.py` script. The options in the script can be obtained with the '--help' flag.

The available options for this script are

`--input`: The main directory to pick input text files (e.g. 'Offshell_inputs_13TeV_2016').

`--templates`: The main directory to pick input histogram files `Hto[decay]_[category]_FinalTemplates_[process name]_[systematic variation].root`.
All files for the same workspace to be created need to be in the same directory.

`--extMassShapes`: The directory to specify where to find any external PDFs. These PDFs are used at the moment to multiply conditional histograms.

`--append`: Output directory specifier, should be unique for each workspace created. Both the workspace and the check plots (see below) would be contained inside this directory.

`--coord`: Template dimensions written as `mass:KD1:KD2/3/int` etc. Ignore the `CMS_(*)_` prefix, which will be prepended automatically.

`--GHmodel`: The model for the parametrization of the total Higgs width.
- Option 0 would exclude width from muF or muV, which is useful for on-shell Higgs parametrizations
- Option 1 adds the GH/GH0 ratio parameter GGsm as a multiplicative factor to muF and muV, which is useful for off-shell parametrizations.
- Option 2 adds GH itself as a multiplicative factor.
- Option -1 adds GGsm=GH/GH0 as a divisive factor
- Option -2 adds GH as a divisive factor.

`--GHrefval`: GH0 MC reference (default is `4.07` MeV)

`--CatScheme`: Categorization scheme flag as mentioned in Section [Creating input text files](Creating-input-text-files).
Current possible options are `inclusive`: Inclusive; `vbfcat`: VBF-tagged and untagged; `vbfvhcat` (default): VBF-, VH-tagged and untagged

`--channel`: Channels to run (default=all meant to run all channels in the `input` directory)

`--category`: Categories to run (default=all turns on all categories specified through the `CatScheme` flag)

`--datadir`: Directory for the location of the data trees. The data trees should be named as `hto[decay]_[category]_[sqrts]_[period].root`.
The coordinates specified with the `--coord` option need to be present as branch names. The tree should have the name `data_obs`.

`--AnomCoupl`: Index to specify the type of anomalous coupling parametrization tested. 0: SM-only, 1: Full parameterization with fai1 and phiai1,
and 2: Parameterization with phi=0 or pi

`--mPOLE`: Pole mass for the Higgs (default is '125' GeV)

`--mLow`: Low m4f boundary, should be specified if `mass` is one of the coordinates passed with the option `--coord` or if the data contains events outside mass range. (def=220)

`--mHigh`: High m4f boundary, should be specified if `mass` is one of the coordinates passed with the option `--coord` or if the data contains events outside mass range. (def=1600)

The following options concern checks done on the PDFs and normalization parameterizations:

`--dopdfproj`: Do PDF projections for cross checks

`--checkpdfs`: Check specified pdfs explicitly. Can specify multiple times. The string passed should (usually) just be the `channel` of the process. Has no effect if `--dopdfproj` is not specified.

`--writeoutput`: Write output to file


Here is an example command one could use to run for on-shell data cards with anomalous couplings:
```
python makeWidthDatacards.py \
  -b --writeoutput --dopdfproj --input Onshell_inputs_AC_13TeV_2016/ --templates templates/2016/a3/Onshell/ --datadir CMSdata/2016/a3/Onshell/ \
  --append outcards/2016/a3/Onshell/ --coord "KD1:KD2:KDint" --GHmodel 0 --CatScheme vbfvhcat --AnomCoupl 2 --mLow 105 --mHigh 140
```
This command would pick 
- input text files from `Onshell_inputs_AC_13TeV_2016`,
- input template files from `templates/2016/a3/Onshell/Hto[decay]_[category]_FinalTemplates_[process name]_[systematic variation].root`,
- input data tree `data_obs` from `CMSdata/2016/a3/Onshell/`,

and record the output workspace and PDF checks inside `outcards/2016/a3/Onshell/`.

After all workspaces are compiled, one can run something like
```
combineCards.py \
  ch10=Onshell_13TeV_2016/hzz2e2mu_Untagged.txt ch11=Onshell_13TeV_2016/hzz4mu_Untagged.txt ch12=Onshell_13TeV_2016/hzz4e_Untagged.txt \
  ch13=Onshell_13TeV_2016/hzz2e2mu_JJVBFTagged.txt ch14=Onshell_13TeV_2016/hzz4mu_JJVBFTagged.txt ch15=Onshell_13TeV_2016/hzz4e_JJVBFTagged.txt \
  ch16=Onshell_13TeV_2016/hzz2e2mu_HadVHTagged.txt ch17=Onshell_13TeV_2016/hzz4mu_HadVHTagged.txt ch18=Onshell_13TeV_2016/hzz4e_HadVHTagged.txt \
  > hzz4l_Prop_All_Onshell_13TeV_2016.txt
```
to first combine all cards into a single one, and then
```
text2workspace.py \
  -m 125 hzz4l_Prop_All_Onshell_13TeV_2016.txt -o hzz4l_Prop_All_Onshell_13TeV_2016.root \
  -P HiggsAnalysis.CombinedLimit.SpinZeroStructure:multiSignalSpinZeroHiggs \
  --PO="allowPMF" --PO="sqrts=13"
```
One should use the additional option `--PO="offshell"` to specify that off-shell model is being considered. One can use `--PO="sqrts=7,8,13"` to specify that the combination is multi-year.
The option `allowPMF` (i.e. 'allow for positive and negative fractions') allows negative fai values useful for real couplings.

