# Goals

In this lab, we want to
- see the W boson
- estimate the background from data using a control region
- determine the W boson cross-section from the event yield and the luminosity determined previously

Half of the class will work with electrons, the other half with muons. We will then compare.

# Preparation for the lab

We have to set up the environment.

    cd CMSSW_7_1_1/src/
    cmsenv
    cd
    cd LPHY2131/analysis/labo3
    ls
    root -l

The content of the directory was already prepared by running the prepare.sh script on day 2.

# Selection of the W events

We have ntuples for data and Monte Carlo events (W+ and W- events produced with MadGraph). Using these files, one can determine the selection criterias needed to get a pure sample, keeping the efficiency high.

In ROOT, start a TBRowser and open the ROOT file for data (electron or muon sample) and simulations (the delphesAnalysisW.root that you created on day 1).

    root [0] new TBrowser

While we were looking at the invariant mass for the Z, this is not possible here, as the neutrino escapes undetected. Still, by momentum conservation we can estimate the transverse component of its momentum. Using the lepton 4-vector and the missing transverse momentum, one defines the transverse mass. This variable will be used here.

    root [1] WeakBosonsAnalysis->Draw("transvMass", "nElectrons>=1")

You will notice that it is much more difficult to get a pure sample. It is also more difficult to simulate that background, mostly driven by QCD events with leptons.
We will therefore measure the background shape in a control region (to be defined) and then do a template fit using the background shape from data on one side and the signal shape from MC on the other side.

We are looking for W bosons decaying into either one electron or one muon, plus one neutrino. How would you select such events based on the content on the ntuples produced on day1?

A natural selection will consist in asking one lepton and some missing transverse momentum. A cut on the isolation and on the Pt of the lepton might again be a good idea. Where should we cut? You can make up your mind by comparing data to Monte Carlo, interactively. Would you suggest additional cuts? What are the expected specificities of the kinematic of a W event? 

# Choice of the control region where to measure the background

As already discussed, there is an irreducible background that comes from QCD events, with leptons produced in jets or wrongly identified (fakes).

Since the background cannot easily be estimated from simulations, we propose to define a control region where it can be measured.
That control region should be 
- as similar as possible to the signal region
- as much as possible free of any signal event
Especially, as we will use the control region to derive the shape of the background for the transverse mass, the kinematics should be the same in both regions.

Given all of the above, how would you define the control region?

# Determination of the cross-section

The fit is easily done with ROOT, but requires some familiarity with the tool. A script is provided to do the fit. It returns the main results in the console. After editing the script, simply run it by executing:

    root -l Wyield.C

Things that should be adapted in the script are:
* the binning (min/max/number of bins)
* the cuts for the signal and control regions (that you just decided)

That script performs the following actions:
- Fills histogram for MC and data for the chosen variable with chosen cuts.
- Fills an histogram with an estimate of the background, obtained from data in a control region.
- Fits MC to data.
- Returns the fraction of signal in data (from the fit) and the scale factor to apply to MC to get the proper normalization.

Knowing the number of selected events, after background substraction, the luminosity measured in lab2, and the selection efficiency (from MC), it is easy to get the cross-section:

    N_W = sigma * L * efficiency = N_data * Purity

    sigma = N_data * Purity / (L * efficiency)

For this, we have of course to assume that the efficiency in data and simulations are the same.
* N_data, Purity, and efficiency are given by the`Wyield.C` script.
* the luminosity is the one obtained on day 2.

How does the cross-section obtained that way compare to the value obtained from MadGraph?
That one can be found on that local link: file:///home/cms-opendata/MG5_aMC_v2_4_2/ppChargedCurrents/crossx.html

# Other studies

1. What is the charge ratio between W+ and W-? Do the results depend on the charge?
2. How could we determine the W boson mass?
3. Does the jet multiplicity behave as for the Z boson studied last time? Do the results depend on the jet multiplicity?