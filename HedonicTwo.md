This is to improve the two residential hedonic models: rsh and rrh. 
We want to bring in one or two logsum-based measures to represent accessibility. The new measures to test are cml15 (Combined Mandatory Logsum 2015) and cnml15 (Combined Non-Mandatory Logsum 2015). It is probably best to remove a number of variables and then try a model with only cml15 or both cnml15.  The variables to remove are: bart1, bart2, bart3a, lrt1, embarcadero, jobs_45, and stanford. With that simpler mode, mwt15 should be positive. Ideally, nwt15 would also be positive (but it they two are fairly correlated so it may not work). The try re-entering some of the variables taken out: bart1 and bart2.
### Computing the Combined Logsum
* data for logsums for HH segments defined by income and auto-sufficiency are at (in the logsums branch) data/2015_06_002_mandatoryAccessibilities.csv and data/2015_06_002_nonMandatoryAccessibilities.csv
* all of the logsum columns in the first table are scaled, divided by in-vehicle time coefficients, and combined based on that HH type's regional share to create a single weighted metric for mandatory accessibility; the same calculations (but with a different in-vehicle time) is used with the second table to create a single non-mandatory accessibility


