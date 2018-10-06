## `fixBadData`

### Description

This function replaces data that is considered erroneous based on comparison with the component parameters specified in the xml component Descriptor files. Values that are beyond the limits specified for a component are replaced using linear interpolation of the nearest surrounding values. Blocks of data that have repeated values are replaced with blocks of data having a similar distribution based on a Two-sample Kolmogorov-Smirnov test of the surrounding data and subsets of these data at a prior sampling time. If no similar distributions are found linear interpolation is used to replace blocks of repeated values that have fewer than 20 missing values.  

### Inputs
    df: A pandas dataframe with the data read from the input files sorted in chronological order.

    setupDir: Path to set up directory with setup.xml.

    listOfComponents: A list of Components in the dataframe.

    runTimeSteps: the unit to up or down sample the data into.

### Output
    pandas.DataFrame of fixed data.