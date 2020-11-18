
These are some examples and ideas for GUIs using lmfit.

Here are some screenshots from a customized GUI for X-ray absorption data, at [XAS Viewer](https://xraypy.github.io/xraylarch/xasviewer/index.html#xasviewer-app)


***
Main Peak fitting window:

[[https://millenia.cars.aps.anl.gov/gsecars/data/Newville/lmfit_gui/XAS_Viewer_PeakFitting_Main.png|width=800px]]


This page show a list of files/spectra on the left.  The top right shows fitting ranges and fit buttons, and drop-downs to select model components.  The bottom half shows a tabbed list of different model components (here 4 components: Line + Lorentzian + 2 Voigt functions).  For each of these, the associated parameters can be given initial values, including "Pick from Plot".

***
Fit Results Page:


[[https://millenia.cars.aps.anl.gov/gsecars/data/Newville/lmfit_gui/XAS_Viewer_PeakFitting_Results.png|width=700px]]


This shows the Fit report: best-fit parameters, correlations, etc for each fit done for a dataset.  This page shows only one, but could show a list of fits done on the dataset.


***
Fit Figure:


[[https://millenia.cars.aps.anl.gov/gsecars/data/Newville/lmfit_gui/XAS_Viewer_PeakFitting_Plot.png|width=800px]]

A typical plot of fit + components.
