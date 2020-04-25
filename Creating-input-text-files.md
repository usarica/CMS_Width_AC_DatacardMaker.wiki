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
The first entry after the 'channel' specifier is the name of the process. The second entry ('1' in this example) specifies the rate multiplier that multiplies the integral read out by the histograms,
and the third entry ('-1' in the example) specifies the luminosity for which the provided histograms are created;
this is why the `lumi` entry is needed since a non-negative number would trigger scaling of the histograms to the luminosity specified through the `lumi` option.

The third entry specifies whether the process is to be treated as a signal or background. The integer '0' indicates the process is a non-interfering background,
and the integer '1' indicates the process is a signal without interference to background.
The integer '2' indicates that it is a compound process with signal and background considered together.
The additional entry 'Options' describes how the PDFs should be constructed for these processes. One can specify multiple options in comma-separated form.
The supported options are
- FileNameAlias='newname': Instead of looking for a file that includes the actual process name in the string, it looks for 'newname' in place of the process name.
- TemplateNameAlias='newname': Instead of searching for a template that incldes the process name in the file, it looks for a template with 'newname' in place of the process name.
- Conditional='KD1': It treats the templates found in the input files as conditional in the 'KD1' dimension.
- nobsint: This option is useful if you are constructing an on-shell process as a compound PDF with on-shell vs off-shell differences in mind. The compound PDF is always parametrized in the form
`mu*P_sig + sqrt(mu*kbkg)*P_int + kbkg*P_bkg` (ignore what 'mu' means for the moment, it will be explained more clearly later on),
so the parameter 'kbkg' directly multiplies the background PDF (and the corresponding normalization component),
instead of being included as a flat or lnN uncertainty.
This special 'kbkg' parameter (one for gluon fusion and another for VBF, ZH, WH) is always included as a 'param' systematic with a central value of '1' and an uncertainty of '0.1' in the final workspace
due to the way off-shell parametrization needs to be constructed (note that a lnN construct would make the central value of the actual nuisance '0+-1',
which would prevent combining cards with different conventions on this parameter).
The `nobsint` option allows this type of off-shell like parameterization by ignoring the 'P_int' contribution, reducing the form to `mu*P_sig + kbkg*Pbkg`.

