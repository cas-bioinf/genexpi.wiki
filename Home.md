Genexpi is a tool to infer or validate genetic networks based on expression time series data. Multiple interfaces are being developed.

* [[CyGenexpi]] - a [Cytoscape](http://cytoscape.org) interface
* [[R]]
* [[Command line]] 
* [Matlab (hosted at BitBucket for reasons)](https://bitbucket.org/martinmodrak/genenetworks) - this one was used in the *DNA mapping and kinetic modelling of the HrdB regulon in Streptomyces coelicolor* paper. The Matlab interface works via calling the [[Command line]] interface.

The core of the inference engine is written in OpenCL wrapped in Java and is contained in the `genexpi-compute` folder. For more details on the method see the [Genexpi paper in BMC Bioinformatics](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2138-x)
