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

