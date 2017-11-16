1. Create an XML file in BEAUti with an MCMC analysis
2. Open the XML file in a text editor
3. Replace the <run line that says something like


    < run id="mcmc" spec="MCMC" chainLength="100000000">

with

    <run id="mcmc" spec="beast.gss.NS" chainLength="20000" particleCount="1" epsilon="1e-12">


Save the XML and you should be able to run with BEAST.