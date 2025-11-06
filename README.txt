# ASPEN: Automated Sedimentation Parameter EstimatioN

Measurements in Analytical Ultracentrifugation are done by watching a sample
sediment by radial data scans of the cell profile at certain time intervals. The
change from scan to scan reveals the sedimenting behaviour of the sample.

This program aims to derive the parameters about the measurement which are
needed for the analysis (Meniscus position, bottom position, useful scan range,
useful sedimentation coefficient range) in a rule based manner.

Further, it interacts with the sedfit commandline interface[1] and automates the
GUI user interaction for full automated analysis of data so the user can inspect
the results asynchronously.

NOTE: The parts of the program that utilize sedfit have only been tested on
      windows, as sedfit is primarily made for windows.


## 1. How to install on windows

* An Installation of python3 is needed. (This package developed on 3.13, any
  later should work).
  The easiest way to install python3 is by following the microsoft store
  package manual.
  https://docs.python.org/3/using/windows.html#the-microsoft-store-package

* Double click the batch script 'setup.bat' to execute the respective batch
  script to install the jupyterlab application and needed packages.
  A terminal should open; if asked, confirm any requests to install packages.
  It uses a virtual python environment and the pip package manager.
  The terminal should close on its own when it is done.
  If it does not close it when you can read the line "Finished, close now."

* A directory with the name 'env' should appear.


## 2. How to run on windows

* Make sure step (1) has been executed and the 'env' directory is present.

* Double click the batch script 'run.bat' to execute the respective batch
  script to start the jupyterlab server.
  A terminal window will open that starts the jupyterlab server.
  A web browser window should open with the application.
  If no browser opens, read the link stated in the terminal output and paste
  it into the browser. (usually 'http://localhost:8888')
  If the interface for 'sedimentation parameter estimation' does not open
  automatically, there should be a sidebar on the left for opening the
  'aspen-sedfitinterface.ipynb' file
  (Information on jupyter notebooks can be obtained in the documentation.
   https://jupyterlab.readthedocs.io/en/latest/)
  NOTE: The source code is not abstracted from the notebook, so thoughtless
        changes in the notebook might cause it to loose functionality.
        Keep a copy of the unaltered notebook or remember where to get it.


## 3. How to stop

* Close the browser tab opened in step (2).

* Go to the terminal window opened in (2).
  Press the [Ctrl] + [C] twice. Confirm the message.
  The terminal window should close by itself, otherwise close it by hand when
  it says "Finished, close now.".



References:
1: Schuck, P., To, S. C., & Zhao, H. (2023). An automated interface for sedimentation velocity analysis in SEDFIT. PLoS Computational Biology, 19(9), e101145
