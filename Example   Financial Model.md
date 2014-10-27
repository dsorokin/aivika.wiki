# Example: Financial Model

The financial model is described in Vensim 5 Modeling Guide, Chapter Financial Modeling and Risk.

It illustrates how you can use the Monte-Carlo simulation and define external parameters 
for the system of recursive diffential equations to provide the Sensitivity Analysis. 

The files are as follows

* [Model.hs] (examples/Financial/Model.hs) defines the simulation model;

* [Experiment.hs] (examples/Financial/Experiment.hs) defines the simulation experiment;

* [MainUsingCairo.hs] (examples/Financial/MainUsingCairo.hs) runs the simulation using the `Cairo` backend;

* [MainUsingDiagrams.hs] (examples/Financial/MainUsingDiagrams.hs) runs the simulation using the `Diagrams` backend.

After launching one single run and 1000 multiple simulation runs, two complete HTML pages were generated. One of the deviation charts is attached below.

![Financial Chart](images/Financial Chart.png)
