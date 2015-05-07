### Usage syntax

`ropsi` - message _No attributes selected_, display help

`ropsi [run|config]` - run simulation

`ropsi [-i][--interactive] config.[engine].[name]` - spexify a name of engine

`ropsi [-i][--interactive] config.[engine].[thrust|fuel|oxidiser]`

`ropsi [-i][--interactive] config.[engine].[fuel|oxidiser].[name]` - specify a name of fuel or oxidiser mixture

`ropsi [-i][--interactive] config.[engine].[fuel|oxidiser].[fspecie(0-9)|ospecie(0-9)]` - specify fuel or oxidiser (0-9) specie name - like CH4, etc.

### Objects

Rocket

Engine

### Example usage 

`ropsi config` - displays current config for rocket

`ropsi config -i[--interactive]` - interactively enter configuration

`ropsi config.engine` - displays current config for engine

`ropsi config.engine.thrust` - displays configured thrust

`ropsi config.engine.thrust=20kg` - sets expected thrust to 20kg (other units to be available - N, kN, MN, lbf, klbf, Mlbf, mT - metric tone)

