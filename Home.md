Crude but effective C# Desktop test application for characterizing the Rf-to-DC transfer characteristic of typical RF detector diodes. Two pieces of test equipment are used: an ESG Signal Generator, HP34401A or similar DVM. Communication with the DVM and Signal Generator is accomplished with VISA. IVI-COM drivers for the DMM were used for development ease. Code comments sometime include the SCPI equivalent commands to the method and properties accessible with the IVI-COM drivers. DVM external trigger is connected to ESG trigger output. Square Wave transition at each point in ESG swept initiates a DC measurement.

The batch testing feature is inspired by high dollar and heavy PC overhead "test sequencers". The simple lightweight approach allowed for hundred of unattended swept RF to DC transfer measurements to be completed and results graphed in short period. Eventually want to add feature to output/wrtte results to database. Currently experimenting with Relation and MongodB for the data.  Trending towards mongoDB for flexible schema. 

HOpefully other find this and get some utility from the initial branch. 

Check out the pages on the wiki.