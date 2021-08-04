# Introduction 

Exporting the results is the very last step in the process if we refer to the general flow chart of the code. Here is a reminder of the steps involved : 

* Reading the xml file 

* Creation of scenes 

* Pre-simulation 

* Start of the simulation 

* **Output of the results**

When the results are exported as a .TSV file, 15 files are created. Here is their description. 

##  _Area 

contains a summary by building of all areas by type and also shows the eco indicators. 

##  _ClimatData 

contains all the data in the .cli file, nothing was calculated by CitySim.  

##  _CM 

contains the calculations of the comfort indices MRT, ITS and Confa 

##  _DL 

 contains the illuminance in the building, in lux, due to the window. near 1,5 meter and far about 5 meter

##  _ET  

contains the evapotranspiration calculations. For example with trees it represents the water to be supplied to the trees. 

##  _HC 

contains the convective heat transfer coefficient for each face. 

##  _Inertia 

contains the thermal inertia. This is calculated during the pre-simulation to give an initial temperature to the surfaces. 

##  _LW 

Contains infrared balance of long wave in Watt/m2. 

##  _SW 

Contains infrared balance of short wave in Watt/m2. 

##  _SWv 

Illuminance visible to the naked eye in [lux]. 

##  _TH 

Contains all the results about District Energy Center. The TH-file is a interesting file that contains a lot of information. 

* **#TimeStep** is every hour of the simulation. 

* **DOC** 

* **DOC** 

* **DOC** 

* **DOC** 

* **DOC** 

* **DOC** 

* **DOC** 

* **DOC** 

* **DOC** 

##  _TS 

Surface temperature given in degrees celcius. and Ke which is the convective conductance in watts/m2*K that represents the sum of the HC for the walls in a zone. Average convective transfer coefficient of walls ONLY. 

##  _VF 

contains Surface View Factor and Ground View Factor.  

##  _YearlyResults

Contains summary about the scene. 

##  _YearlyResultsPerBuilding 

Contains the summary about Heat demand and Cool demand for each Building. 