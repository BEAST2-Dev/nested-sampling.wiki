1. Create an XML file in BEAUti with an MCMC analysis
2. Open the XML file in a text editor
3. Replace the <run line that says something like


    < run id="mcmc" spec="MCMC" chainLength="100000000">

with

    <run id="mcmc" spec="beast.gss.NS" chainLength="20000" particleCount="1" epsilon="1e-12">


Save the XML and you should be able to run with BEAST. The estimates for marginal likelihood and standard deviation will be printed on the screen output.

If you are interested in the posterior samples, you need an "NSLogger" for the tracelog. For this, you replace

    <logger id="tracelog" ...

with

    <logger id="tracelog" spec="NSLogger" ...

To post-process the file and get estimates for quantities of interest, you can use the NSLogAnalyser. The easiest way to start the analyser is by starting BEAUti, select menu File/Launch Apps, and a window pops up where you can choose the "NSLogAnalyser" icon to launch.