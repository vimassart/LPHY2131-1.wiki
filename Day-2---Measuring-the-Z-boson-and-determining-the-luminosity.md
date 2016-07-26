# Goals

In this lab, we want to 
- see the Z boson
- measure the mass and width; understand the limitations of the approach
- determine the purity (estimate the background)
- determine the luminosity, from the number of Z events observed
- study the jet multiplicity if these events, and compare to MC predictions

Half of the class will work with electrons, the other half with muons. We will then compare.

# Preparation for the lab

We have to set up the environment and to copy some files to the work area (more precisely, we will create symbolic links to the files available).

    cd CMSSW_7_1_1/src/
    cmsenv
    cd
    cd LPHY2131/analysis
    ./prepare.sh 
    cd labo2
    ls
    root -l

So, we use the same procedure than on day 1 to setup the environment, move back to home, move to the analysis directory, run the prepare.sh script (that creates links to root files in the labo2 and labo3 subdirectories), move to the labo2 subdirectory and finally start ROOT.

# Selection of the Z events

We have ntuples for data and Monte Carlo events (Drell-Yann events produced with MadGraph).
Using these files, one can determine the selection criterias needed to get a pure sample, keeping the efficiency high.

We are looking for Z bosons decaying into either electrons or muons. How would you select such events based on the content on the ntuples produced on day1?

In ROOT, start a TBRowser and open the ROOT file for data (electron or muon sample) and simulations (the delphesAnalysisZ.root that you created on day 1).

    root [0] new TBrowser

In the browser, open the file and the ntuple in the file (double click). By clicking on variable names, you get plots of that quanity for all events in the file. In the console, it is easy to draw the variables for a subset of events:

    root [1] WeakBosonsAnalysis->Draw("ElectronsPt[0]", "nElectrons==2")

In that example, you draw the Pt of the first electrons (electrons are sorted by Pt) for events with two electrons. By default, the previous histogram is replaced when you issue that command. To superimpose two plots, add a third argument with the `"same"` string:

    root [2] WeakBosonsAnalysis->Draw("ElectronsPt[1]", "nElectrons==2", "same")

In that example, you superimpose the Pt distribution of the second electrons. Remember that the electrons are sorted in Pt.

You can also do 2D plots of one variable against the other:

    root [2] WeakBosonsAnalysis->Draw("ElectronsPt[1]:ElectronsPt[0]", "nElectrons==2")

Many more possibilities are available. Check the ROOT documentation.

A natural selection will consist in asking two leptons of the same flavor. A cut on the isolation and on the Pt of these leptons might also be a good idea. Where should we cut? You can make up your mind by comparing data to Monte Carlo, interactively.
Would you suggest additional cuts? What about jets and missing transverse momentum?

# Determination of the purity

Even with a good selection, there may be remaining background events. To estimate this, we will do a fit of the data with two templates:
- invariant mass distribution of Z events from MadGraph
- invariant mass distribution for the background, with an ad hoc analytical distribution.
This will gives us an estimate of the purity.

The fit is easily done with ROOT, but requires some familiarity with the tool. A script is provided to do the fit. It returns the main results in the console. After editing the script, simply run it by executing:

    root -l Zyield.C

Things that should be adapted in the script are:
* the binning (min/max/number of bins)
* the cuts (that you just decided at the previous step)
* the analytical form for the background contribution, and the value of the parameters.

# Determination of the luminosity

Knowing the number of selected events, the purity, the Z cross-section (from MadGraph) and the selection efficiency, it is easy to get the luminosity:

N_Z = sigma * L * efficiency = N_data * Purity

For this, we have of course to assume that the efficiency in data and simulations are the same.
* the cross-section is given by MadGraph and can be found in the MadGraph folder where you produced the MC sample: MG5_aMC_v2_3_3/ppNeutralCurrents/crossx.html
* the efficiency is given by the number of MC events passing your cuts divided by the number of generated events (100000)
* N_data, Purity, and N_Z (the product of the two) are given by the`Zyield.C` script.

Good to know: we run on a subset of the 2010 data. The total luminosity for 2010 was 41.47/pb.
<img src=http://cms-service-lumi.web.cern.ch/cms-service-lumi/publicplots/int_lumi_per_day_cumulative_pp_2010_log.png width=600 />

# Other studies

1. From a fit of the Z mass distribution (use the `makePlot.C` script below), determine the Z boson mass and its width. Does it match your expectations?
2. Look at events with one jet. What is the angle between the lepton pair and the jet? How does the Pt of the jet and the Pt of the lepton pair compare. Is that expected? What is the origin of that jet?
3. Look at the jet multiplicity. Does the MC reproduce the data? What if you generate events at NLO? Try to fit with a power law or an exponential. Why does it work?
4. Compare electrons and muons samples. Are the results the same?
5. Look at events with one electron and one muon. Do we expect such events from a Z boson?  Ask for two additional jets. What are these events in data?

# ROOT tricks and scripts

ROOT is a powerful but complex tool to do data analysis. Basics operations are simple and will be exemplified below, but much more advanced things can be done.
Sample scripts are also provided for some of the more advanced actions, but will have to be sometimes adapted to the precise use in this lab. 
Complementary documentation can be found in a dedicated page and on the ROOT webpage.

## Plotting and filtering

Simple plotting can be performed by using the Draw method of the ROOT TTree object. It takes three arguments:
- the variable (or combination of) to draw
- the cuts used to filter the events
- the drawing options (graphical)

In the expression for the variable, one can also redirect the result in an existing histogram by using the `variable>>histoName` synthax. This is an easy way to (1) define the binning (range + number of bins) (2) have access to the resulting histogram later on in the console or in a script.

We propose that you run root in the analysis directory. Sample scripts are located in the examples directory.

Typical session:

    gROOT->LoadMacro("functions.C");
    gStyle->SetOptFit(111111);
    TFile* data_file = TFile::Open("LPHY2131tree.root");
    data_file->cd("LPHY2131analysis");
    WeakBosonsAnalysis->Draw("nJets","nElectrons==2 && ElectronsPt[0]>20")

## Fitting

We are also interested to do a fit of the Z peak with the proper analytical function. This can be done interactively using the fit tool (right click on the histogram you want to fit) but is limited to basic functions. 

Some more functions are defined in `function.C`, like the Voigt function, well suited in our case. To use it:

    TF1 *func = new TF1("myVoigt", myVoigt ,low, high,4);
    func->SetParameter(0,10.0);   func->SetParName(0,"const");
    func->SetParameter(1,90.0);   func->SetParName(1,"mean");
    func->SetParameter(2,3.0);    func->SetParName(2,"sigma");
    func->SetParameter(3,3.0);    func->SetParName(3,"gamma");
    htemp->Fit("myVoigt","LLR","SAME");

## Provided scripts

Two scripts are provided to automatize some of the analysis steps. They can be used both as tools and as examples for writing your own scripts or for interactive analysis.

###Extracting the MC scale factor from a fit to data: `Zyield.C`

That script performs the following actions:
- Fills histogram for MC and data for the chosen variable with chosen cuts.
- Fits MC to data, taking into account a background contribution described by an analytical function.
- Returns the fraction of signal in data (from the fit) and the scale factor to apply to MC to get the proper normalization.

It is configured by editing the constants at the beginning of the script. You should already know about the selection cuts before using that script.

### Combined display: `makePlot.C`

That script performs the following actions:
- Fills histogram for MC and data for the chosen variable with chosen cuts.
- Does a fit of the data with a Voigt function
- Displays Data, MC and the fit in a relatively nice way.

Note : Write down the scale factor given by de Zyield.C and modify the makeplot.C script with the correct scale factor.
Note that the script does not display the background contribution (if any).