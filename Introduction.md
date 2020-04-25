This is a repository to be able to acquire histograms and unbinned data from a set of files, define up to 3 binning quantities, and finally produce ROOT files with embedded RooWorkspaces.
It is designed to make sure on-shell anomalous coupling analyses can be done together with width + AC constraints.

When constructing the model, the first step of creating the data cards in this workflow is to create text files to specify the processes, and the systematics associated with them.
Based on the process name and systematic types, the histograms should be put at a desired location. The histogram names and file names need to follow a certain convention.
This step is described in Section [Creating input text files](Creating-input-text-files.md).

After writing the input text files and creating the files that contain the histograms, the script `makeWidthDatacards.py` can be used to run to collect them and convert them into a RooWorkspace.

Finally, one needs to run `text2workspace.py` script provided by the Higgs Combination tool. The model to use with this script would be `SpinZeroStructure.py::multiSignalSpinZeroHiggs`.

