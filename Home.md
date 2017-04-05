Welcome to the XA-and-XD-HealthCheck wiki!

# FAQ:

****Q:**** How can I add multiple recipient? <br>
****A:**** Add them comma separated in the XML.

<br>

****Q:**** I receive Error: "New-Variable : Cannot overwrite variable EnvironmentName " <br>
****A:**** Run the Script non interactive, see https://github.com/sacha81/XA-and-XD-HealthCheck/issues/28
****A2:**** Take Version > 1.28 there are fixed some Bugs.


# Known Errors:

****Error Message according LHC**** Farms without the ability to handle Local Host Cache will present an Error message. This is currently not handled by the Script.
<br><br>
****Performance Counters on non english OS**** The performance counter currently are only handlet correct on OS installed in english, Multilanguage would be possible (http://www.powershellmagazine.com/2013/07/19/querying-performance-counters-from-powershell/) but is not yet implemented. <br>
https://github.com/sacha81/XA-and-XD-HealthCheck/issues/39
