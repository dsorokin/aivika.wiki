# Example: Financial Model

The financial model is described in Vensim 5 Modeling Guide, Chapter Financial Modeling and Risk.

It illustrates how you can use the Monte-Carlo simulation and define external parameters 
for the system of recursive diffential equations to provide the Sensitivity Analysis. 

The files are as follows

* file [Model.hs] (examples/Financial/Model.hs) defines the simulation model;

* file [Experiment.hs] (examples/Financial/Experiment.hs) defines the simulation experiment;

* file [MainUsingCairo.hs] (examples/Financial/MainUsingCairo.hs) runs the simulation using the `Cairo` backend;

* file [MainUsingDiagrams.hs] (examples/Financial/MainUsingDiagrams.hs) runs the simulation using the `Diagrams` backend.

To enable the parallel simulation, you should compile it with option `-threaded` and 
then pass in other options `+RTS -N2 -RTS` to the executable if you have a dual core 
processor without hyper-threading. Also you can increase the number of parallel threads 
via option `-N` if you have a more modern processor.

When running the simulation with help of the `MainUsingCairo.hs` script, the following output
HTML pages were received:

* the results of [Single Run] (http://examples/Financial/experiment/index.html)  ;

* the results of [Monte-Carlo Simulation] (examples/Financial/experiment(2)/index.html).
