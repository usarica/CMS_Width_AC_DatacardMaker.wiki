In the repository `test` directory, there are many examples of on-shell or off-shell input text files.
In this section, we will follow
[test/Onshell_inputs_AC_13TeV_2016/inputs_2e2mu_JJVBFTagged.txt](https://github.com/usarica/CMS_Width_AC_DatacardMaker/blob/master/DatacardMaker/test/Onshell_inputs_AC_13TeV_2016/inputs_2e2mu_JJVBFTagged.txt)
as our walkthrough example.

The input card needs to start with
```
sqrts 13
period 2016
decay 2e2mu
lumi 35.921875594646
category JJVBFTagged
```
The first entry specifies the collision energy, and the second entry specifies the data period. The luminosity is taken from the `lumi` entry.
The decay channel, in this example `2e2mu`, is specified by the `decay` specifier. The decay modes currently supported are
`4mu`, `4e`, `2e2mu`, `2mu2e`, `2e2nu`, `2mu2nu`, `enumunu`, `enuenu`, or `munumunu`. More can be added
[here](https://github.com/usarica/CMS_Width_AC_DatacardMaker/blob/master/DatacardMaker/python/InputCardReader.py#L81-L92)
and again [here](https://github.com/usarica/CMS_Width_AC_DatacardMaker/blob/master/DatacardMaker/test/makeWidthDatacards.py#L135)
if desired.
The category label needs to match a set of predefined labels selected based on the `-c/--CatScheme` option passed to `makeWidthDatacards.py`.
Currently `makeWidthDatacards.py` supports the options and related category names below:
```
inclusive: Inclusive
vbfcat: JJVBFTagged, Untagged
vbfvhcat: JJVBFTagged, HadVHTagged, Untagged
```
One can add more of such options and category names
[here](https://github.com/usarica/CMS_Width_AC_DatacardMaker/blob/master/DatacardMaker/python/CategoryHelper.py#L21-L30)

Next, one needs to add the processes (specified as 'channels'):
```
channel ggZZ 1 -1 2 Options:nobsint
channel VBF 1 -1 2 Options:nobsint
channel ZH 1 -1 2 Options:nobsint
channel WH 1 -1 2 Options:nobsint
channel ttH 1 -1 1
channel bbH 1 -1 1
channel bkg_qqzz 1 -1 0
channel zjets 1 -1 0
```
The first entry after the 'channel' specifier is the name of the process. 'zjets' and 'zx' are always treated as data-driven (see below).
The second entry ('1' in this example) specifies the rate multiplier that multiplies the integral read out by the histograms,
and the third entry ('-1' in the example) specifies the luminosity for which the provided histograms are created.
The input histogram integrals are expected to be normalized to unit luminosity except if the process is data-driven,
where the histogram normalization is not multiplied by the actual luminosity used for the data card (but it is still multiplied by the 'rate' parameter).

The third entry specifies whether the process is to be treated as a signal or background. The integer '0' indicates the process is a non-interfering background,
and the integer '1' indicates the process is a signal without interference to background.
The integer '2' indicates that it is a compound process with signal and background considered together. If the process name starts with 'gg', 'tt' or 'bb' and the process uses this compound type,
the process will be auto-detected as having a gluon-fusion like parametrization of HVV couplings; otherwise if the process is still compound, it will be treated as having an EW-like parametrization.
The additional entry 'Options' describes how the PDFs should be constructed for these processes. One can specify multiple options in comma-separated form.
The supported options are
- FileNameAlias='newname': Instead of looking for a file that includes the actual process name in the string, it looks for 'newname' in place of the process name.
- TemplateNameAlias='newname': Instead of searching for a template that incldes the process name in the file, it looks for a template with 'newname' in place of the process name.
- Conditional='KD1': It treats the templates found in the input files as conditional in the 'KD1' dimension (allowed dimensions are 'KD1', 'KD2', 'KD3' to specify the axes).
- DataDriven: This option prevents multiplying the process normalization by the luminosity.
- nobsint: This option is useful if you are constructing an on-shell process as a compound PDF with on-shell vs off-shell differences in mind. The compound PDF is always parametrized in the form
`mu*P_sig + sqrt(mu*kbkg)*P_int + kbkg*P_bkg` (ignore what 'mu' means for the moment, it will be explained more clearly later on),
so the parameter 'kbkg' directly multiplies the background PDF (and the corresponding normalization component),
instead of being included as a flat or lnN uncertainty.
This special 'kbkg' parameter (one for gluon fusion and another for VBF, ZH, WH) is always included as a 'param' systematic with a central value of '1' and an uncertainty of '0.1' in the final workspace
due to the way off-shell parametrization needs to be constructed (note that a lnN construct would make the central value of the actual nuisance '0 +- 1',
which would prevent combining cards with different conventions on this parameter). See also below on 'kbkg_gg'.
The `nobsint` option allows this type of off-shell like parameterization by ignoring the 'P_int' contribution, reducing the form to `mu*P_sig + kbkg*P_bkg`.

Once the processes are defined, one can define the systematics associated with each set of processes. Here are a few ways you can specify them:
```
systematic lumiUnc lnN ggZZ:1.025 VBF:1.025 ZH:1.025 WH:1.025 ttH:1.025 bbH:1.025 bkg_qqzz:1.025 # (A1)
systematic BRhiggs_hzz4l lnN ggZZ:1.02 VBF:1.02 ZH:1.02 WH:1.02 ttH:1.02 bbH:1.02 # (A2)
systematic kbkg_gg param 1:0.1:0:2 # (B)
systematic CMS_scale_j_13TeV_2016 template ggZZ:0:1 VBF:0:1 ZH:0:1 WH:0:1 ttH:0:1 bbH:0:1 bkg_qqzz:0:1 # (C1)
systematic CMS_scale_pythia template ggZZ:0:1 VBF:0:1 ZH:0:1 WH:0:1 ttH:0:1 Range:-1:1 # (C2)
systematic QCDscale_fac_VV template bkg_qqzz:0:1 Options:normonly # (C3)
systematic CMS_scale_e template ggZZ:0:1 VBF:0:1 ZH:0:1 WH:0:1 ttH:0:1 bbH:0:1 Options:shapeonly # (C4)
```
The first entry after the 'systematic' specifier is the name of the nuisance parameter, just like how they would be referenced in any Higgs Combination tool data cards.
The second entry is the type of the systematic uncertainty. The supported types are `lnN`, `param`,
and `template`. The next set of entries specify for which processes the specified systematic uncertainty should be included.
- For 'lnN' uncertainties, the format is either `[process]:[variation]` or `[process]:[variation low]:[variation high]`. The uncertainty name 'lumiUnc' in example (A1) is a special placeholder for
'lumi_[sqrts]TeV_[period]', where '[sqrts] and '[period]' are taken from the `sqrts` and `period` entries at the top of the input file. Example (A2) would be a regular example for this type.
- For 'param' uncertainties, since they are internal to the PDFs already, no process is specified. Instead, the syntax follows `[central value]:[1-sigma unc.]:[min. parameter value]:[max. parameter value]`.
If the min. and max. values are not given, they default to -7 and +7, respectively.`This type is usually only relevant for the 'kbkg_gg' parameter.
Notice that VBF, WH, and ZH processes have an equivalent 'kbkg_VBF' inside their PDF and normalization for future use, and this nuisance is frozen at the time of performing likelihood scans.
- for 'template'-type uncertainties, the syntax is `[process]:[central value]:[deviation at the provided histogram variations]` as shown in Example (C1).
The default range is [-3, +3], unless a different range is specified as in Example (C2). Additional options can be given through the 'Options:' entry.
Currently, the options `normonly` (do not apply variation to shapes) and `shapeonly` (do not apply variation to the normalization) are supported.

These specifiers finalize the input text file. As mentioned before, the user needs to provide input files with histograms using a naming convention consistent with the process and systematic names.
The conventions are as follows:
- The file names should always follow 'Hto[decay]_[category]_FinalTemplates_[process name]_[systematic variation].root' according to the input specifiers in each of the processes.
- The '[systematic variation]' has to be either 'Nominal' for the central variation, or for any of the template-type variations, '[syst. name]Up' and '[syst. name]Down' (e.g. CMS_scale_j_13TeV_2016Up, CMS_scale_j_13TeV_2016Down).
For example, if one would like to acquire 'CMS_scale_j_13TeV_2016' shape variations for the 'WH' process in the '2e2mu' channel and the 'JJVBFTagged' category, one would need the files
`Hto2e2mu_JJVBFTagged_FinalTemplates_WH_Nominal.root` (central variation regardless of any systematic),
`Hto2e2mu_JJVBFTagged_FinalTemplates_WH_CMS_scale_j_13TeV_2016Up.root`, and `Hto2e2mu_JJVBFTagged_FinalTemplates_WH_CMS_scale_j_13TeV_2016Down.root`.
- For processes with simple PDF construction (channel type specifier being 0 or 1), the name of the template in each file should be called `T_[proc. alias]`, where '[proc. alias]'
is either the process name itself, or the name specified by he `TemplateNameAlias` option if there is one. This is regardless of which syatematic variation is considered.
Notice that the template inserted in the workspace will be given a unique name based on the process, decay channel, category, sqrts and data period.
- If the process is compound and is gluon fusion-like based on the process name, as mentioned above, the expected template names are
`T_[process name]_Sig` (SM signal `a1^2` contribution), `T_[process name]_Sig_ai1_1_Re` (SM-BSM Signal component interference, scaling with `a1^1*ai^1`),
`T_[process name]_Sig_ai1_2` (BSM signal `ai^2` contribution);
`T_[process name]_Int_Re` (SM sig. - bkg. interference, scaling with `a1^1`), `T_[process name]_Int_ai1_1_Re` (BSM sig. - bkg. interference, scaling with `ai^1`); and
`T_[process name]_Bkg` (SM bkg.). If you are analyzing couplings and phases, you also need the 'Re'->'Im' templates.
- If the process is compound and is EW-like instead, as mentioned above, the expected template names are
`T_[process name]_Sig` (SM signal `a1^4` contribution), `T_[process name]_Sig_ai1_1_Re` (SM-BSM signal component interference, scaling with `a1^3*ai^1`);
`T_[process name]_Sig_ai1_2_PosDef` (or `T_[process name]_Sig_ai1_2_Re`, treated interchangibly if coupling phases are not analyzed) (SM-BSM signal component interference, scaling with `a1^2*ai^2`);
`T_[process name]_Sig_ai1_3_Re` (SM-BSM signal component interference, scaling with `a1^1*ai^3`), `T_[process name]_Sig_ai1_4` (BSM signal `ai^4` contribution);
`T_[process name]_Int_Re` (SM sig. - bkg. interference, scaling with `a1^2`), `T_[process name]_Int_ai1_1_Re` (BSM sig. - bkg. interference, scaling with `a1^1*ai^1`),
`T_[process name]_Int_ai1_2_Re` (BSM sig. - bkg. interference, scaling with `ai^2`); and
`T_[process name]_Bkg` (SM bkg.).
