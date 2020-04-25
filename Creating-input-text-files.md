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
[here](https://github.com/usarica/CMS_Width_AC_DatacardMaker/blob/master/DatacardMaker/python/InputCardReader.py#L81-L92) if desired.



