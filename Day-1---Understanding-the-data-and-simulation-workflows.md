# Looking at the 2010 CMS data
Data comes in different formats, from bulky raw data to compact processed and skimmed data. 
In CMS, it goes like this (for that period):

    RAW -> RECO -> AOD -> PAT -> Ntuples

* RAW data is a binary format. It is compact but proprietary and requires a lot of knowledge about the detector electronics to be decoded.
* RECO data contains higher level objects (tracks, calorimeter clusters, electrons, ...). It typically takes a lot of disk space (because low-level data is kept) but can be the starting point of data reprocessing.
* AOD (for Analysis Object Data) is a thinner data format where only the high-level calibrated objects are retained. It is centrally produced. These are the AOD files that CMS made public.
* PAT (for Physics Analysis Toolkit) is an even more simplified dataformat, typically produced by each analysis team. They typically contain only the subset of objects needed for a given study.
* Ntuples are simple data tables generally containing simple float quantities. Very compact, these are the files that we usually use in the interactive analysis.

In this lab, we will inspect AOD files with the event display tool of CMS, then produce a small ntuple. In the second lab, we will analyze larger ntuples produced by our IT team in advance of the lab.

## Event vizualization

In a fresh terminal, run the following:

    cd  CMSSW_5_3_32/src/
    cmsenv
    cmsShow root://eospublic.cern.ch//eos/opendata/cms/Run2011A/DoubleElectron/AOD/12Oct2013-v1/20000/0014CE62-9C3E-E311-8FCC-00261894389F.root
    cmsShow root://eospublic.cern.ch//eos/opendata/cms/Run2011/DoubleMu/AOD/12Oct2013-v1/20000/045CCED6-033F-E311-9E93-003048678F74.root

1. What kind of events do you see?
2. Do you see electrons or muons?
3. Try to filter the events. You can for example enforce the muon trigger (HLT_Mu9). Wait about 5 minutes for the filtering to take place, then close the popup. You should get 38 events selected out of 9910.

## Processing data to create a ntuple

The data directory contains a sample of type "PAT". It contains some
preprocessed events, similar to the AOD just visualized, but filtered and slimmed down (only the high-level info). We will process it and create a ntuple with the information relevant for this lab.

    cd Labo/WeakBosonsAnalyzer

Take some time to look at the code in src/WeakBosonsAnalyzer.cc
This analysis code accesses the information in the PAT (using the CMS library) and create a simple file that can be read by the ROOT standalone software.

To run the code on few events:

    cd test
    vi weakBosonsAnalyzer_cfg.py

Change the input to point to the file you want to read. The files in data contain  events each. You can run on the whole file by setting the number of events to "-1". Then run the code:

    cmsRun weakBosonsAnalyzer_cfg.py

When this is done, you can run ROOT to look at the result:

    root -l LPHY2131tree.root
    root [0] new TBrowser

# Simulating Monte Carlo (MC) events to compare to

To understand what the data contains, a standard approach consist in simulating event using Monte Carlo techniques to reflect the best of our understanding of the theory. By emulating the detector response and the analysis workflow, we obtain files that can be compared to data.

In this case, we will use MadGraph to simulate events of interest (pp->Z->l+l- and pp->W->lnu), pass them through a simplified detector simulation (Delphes) and produce a ntuple with the same format as for data.

## Running MadGraph

Start MadGraph:

    cd CMSSW_7_1_1/src/
    cmsenv
    cd ../..
    cd MG5_aMC_v2_3_3/
    ./bin/mg5_aMC

Generate Drell-Yann events:

    MG5_aMC>generate p p > l+ l-
    MG5_aMC>output ppNeutralCurrents
    MG5_aMC>open index.html
    MG5_aMC>launch ppNeutralCurrents

On the first prompt, enable "Pythia".

_PYTHIA is a computer simulation program for particle collisions at very high energies._
_Some of the features PYTHIA is capable of simulating are Hard and soft interactions, Parton distributions, Initial/final-state parton showers, Multiple interactions, Fragmentation and decay, etc._
_PYTHIA is used here to perform the hadronization of final state quarks, and to simulate both initial state and final state radiations._

On the second prompt, edit the run card (2) and change the beam energies from 6.5 TeV to 3.5 TeV.

_Various parameters can be modified in the run card. This goes from the number of events (the default 10k is perfect in our case), some cuts (for example on the minimum Pt of some particles), or the beam energy._
_The default beam energy corresponds to 2015 run conditions (13TeV in the center of mass frame) and should be changed to 3500 GeV to match the 2010 conditions._

Then, repeat the operation to generate W bosons leptonic decays:

    MG5_aMC>generate p p > l- vl~
    MG5_aMC>add process p p > l+ vl
    MG5_aMC>output ppChargedCurrents
    MG5_aMC>open index.html
    MG5_aMC>launch ppChargedCurrents

Again, on the first prompt, enable "Pythia".
On the second prompt, edit the run card (2) and change the beam energies from 6.5 TeV to 3.5 TeV.

_By default, and as just described, the simulation is performed at leading order (LO). To perform the simulation at next-to-leading order (NLO) it is enough to add "[QCD]" at the end of the process string. In that case, Pythia is not used, as the hadronization is performed internally by another method adapted to NLO._

Then, we quit:

    MG5_aMC>quit

Finally, we will unzip the results:

    gunzip ppChargedCurrents/Events/run_01/tag_1_pythia_events.hep.gz
    gunzip ppNeutralCurrents/Events/run_01/tag_1_pythia_events.hep.gz

## Running Delphes

You just generated MC events, with sets of particles as they would emerge from the collisions. The next step is to emulate the detector response. We use for that Delphes, a standalone public tool that emulates a simplified version of the CMS detector.

    cd ../Delphes-3.3.2
    cp ~/LPHY2131/analysis/delphes_card_CMS_mod.tcl cards/
    ./DelphesSTDHEP cards/delphes_card_CMS_mod.tcl ppChargedCurrents.root ../MG5_aMC_v2_4_2/ppChargedCurrents/Events/run_01/tag_1_pythia_events.hep
    ./DelphesSTDHEP cards/delphes_card_CMS_mod.tcl ppNeutralCurrents.root ../MG5_aMC_v2_4_2/ppNeutralCurrents/Events/run_01/tag_1_pythia_events.hep

## Visualizing the events

We can now look as the events as we did for data:

    root -l examples/EventDisplay.C'("cards/delphes_card_CMS.tcl","ppChargedCurrents.root")'

What are the similarities and differences between the two types of events?

## Processing the events to generate a ROOT ntuple

Finally, we will produce a ntuple similar to the one we have for data, using the `CreateTreeFromDelphes` script. You can briefly look at it and then run the conversion:

    cp ~/LPHY2131/analysis/CreateTreeFromDelphes.C .
    root -l
    root [0] gSystem->Load("libDelphes.so")
    root [1] .L CreateTreeFromDelphes.C++
    root [2] CreateTreeFromDelphes("ppChargedCurrents.root","delpheAnalysisW.root")
    root [3] CreateTreeFromDelphes("ppNeutralCurrents.root","delpheAnalysisZ.root")

You can look at the resulting files... how does it compare to what we have for data?
