### Usage syntax

`ropsi` - message _No attributes selected_, display help

`ropsi engine.name=Alaska`

`ropsi fuel.species=CH4,H2O`

`ropsi [run|config]` - run simulation or perform configuration

`ropsi [-i][--interactive] config.[engine].[name|thrust|propellant]`

`ropsi [-i][--interactive] config.[engine].[fuel|oxidiser].[name]` - specify a name of fuel or oxidiser mixture

`ropsi [-i][--interactive] config.[engine].[fuel|oxidiser].[fspecie(0-9)|ospecie(0-9)]` - specify fuel or oxidiser (0-9) specie name - like CH4, etc.

### Objects

Rocket

#### Engine

* name
* thrust
* propellant

#### Propellant 

* name
* ratio type (O/F, phi)
* fuel to oxidizer ratio (fixed or variable)
* ratio mass type: mass, molecular

Stages: 

* entry (liquid, solid or gaseus)
* pre-combustion (gaseous)
* combustion (gaseous)

#### Fuel / Oxidizer

* name
* species list - e.g. `"O2, N2, CO2"
* species ratio (fixed or variable) - in variable ratio definition provide: name of specie, start, end and step mass - e.g. `(specie="O2", start=0.1, end=0.5, step=0.1)`, with fixed ratio: `(specie="O2", start=0.2)`

### Example usage 

`ropsi config` - displays current config for rocket

`ropsi config -i[--interactive]` - interactively enter configuration

`ropsi config.engine` - displays current config for engine

`ropsi config.engine.thrust` - displays configured thrust

`ropsi config.engine.thrust=20kg` - sets expected thrust to 20kg (other units to be available - N, kN, MN, lbf, klbf, Mlbf, mT - metric tone)


```
File name: eng1.rcfg
--------------------
File starts >>>
--------------------
# Comment Line.
# Configuration Fie for ROPSI
# Editor should not wrap the lines!

encoding=UTF-8			# |O|
engine.name=Kobra		# |O|
engine.thrust=20 [kg]		# |R|
engine.fuel.specie_0.name=CH4 (g)	# |R|
engine.fuel.inlet_temperature=300 [K]	# |O|
engine.fuel.specie_0.start=0.1 	# |C| Required only if more than one fuel specie is present in fule mixture
engine.fuel.specie_0.end=1	# |C| See above (report error if set for only one fuel specie!)
engine.fuel.specie_0.step=0.1	# |C| See above
engine.oxidiser.specie_0.name=O2 (g)		# |R|
engine.oxidiser.inlet_temperature=300 [K]	# |O|
engine.of_ratio.fixed=1		# |C| overrides start-step-end ratios! Cannot be set if phi_ratio exisits
engine.phi_ratio.fixed=1 	# |C| alternative ratio to OF. Cannot be set if of_ratio exisits
engine.of_ratio.start=0.1	# |C| alternative for fixed (cannot be set if fixed is set!)
engine.of_ratio.step=0.1	# |C| alternative for fixed (cannot be set if fixed is set!)
engine.of_ratio.end=1.0		# |C| alternative for fixed (cannot be set if fixed is set!). Must be set if .start is set.

# Comment: EOF
--------------------
File ends <<<
--------------------
# Validations:
# - report error if string starts without or comment sign (#)

# Parsing logic
# - look for pre-defined names
# - value is set always after = sign
# - size of chacaters (upper/lower) does not matter
# - empty lines are ignored
# - only single ratio type can be used
# - if inlet temperature is not defined, then default (???) value is used for
#   gaseous or/and liquids / criogenics
# - spaces and tabs are ignored (ignore white spaces)
# - if the same attribute is set again (duplicate) it can either be
#   overwritten or error is raised (set in settings)?
# - have a map of pre-defined names to data structures/classes/attributes
# - define list of required attributes and validate if they are filled-in
# - each line can have single attribute, value of attribute is finished by end
#   of line symbol
# - encoding is optional, if ommitted then UTF-8 is used
# - numbers are entered with leading space(s) or tab(s) and units in square brackets
# - ??? dot or comma - how to interpret (use OS locales or override in this
#   file)

# Parsing concepts:
# - INPUT: fully qualified name of attribute
# - FLAG: Required, Optional, Conditional
# - OUTPUT: class and method to set
# - SECOND PASS LOGIC: executed for 'Conditional' FLAG - 
```