We are part of the [#WirVsVirus](https://www.bundesregierung.de/breg-de/themen/coronavirus/wir-vs-virus-1731968) hackathon.

# Vision
This project aims to create a population density measurement system that can be employed locally (e.g. within a large store) or regionally (e.g. within a city's parks and squares).
Data collected and derived will be made available via graphical user interfaces and will be made available to downstream applications.

The system supports management and acquisition of population density data using multiple and diverse acquisition frontends.


[TBD: TECH DESCRIPTION HIGH LEVEL]
This projects aims to create a population density measurement system that can then serve downstream applications through raw data, historical statistics and graphical representation.

### Features (work in progress, and planned/idea)
* live monitoring of areas of interest
  * intuitive graphical representation of population density
  * thresholds for maximum density => green/yellow/red
* support for multiple and diverse acquisition frontends
  * wifi sniffing data (work in progress)
  * support smartphone app as downstream application and for data acquisition (idea)
  * support anonymized (live) cell tower data (idea)
  * support BT sniffing data (idea)
* management of acquisition frontends (idea)

## Tech Overview
This system can be seen as a simple three-stage pipeline:
* [Data Acquisition](https://github.com/michael-lenz/WVV_-72_crowd_density/wiki/Data-Acquisition)
* [Data Aggregation, Processing](https://github.com/michael-lenz/WVV_-72_crowd_density/wiki/Data-Processing)
* [Data Display](https://github.com/michael-lenz/WVV_-72_crowd_density/wiki/Data-Display-Frontend(s))

Also, the aggregated data and frontend can be leveraged by [Downstream Applications](https://github.com/michael-lenz/WVV_-72_crowd_density/wiki/Downstream-Applications)

Looks kinda like this:
![](https://github.com/WVV-0012-72/design/blob/master/tech%20overview.png)

## TBD
*Separate Repositories for the various architecture components (?)


## Resources
* [#WirVsVirus](https://www.bundesregierung.de/breg-de/themen/coronavirus/wir-vs-virus-1731968)
* [Slack Channel](https://app.slack.com/client/T0104UWB020/C01053XDKMZ)
* [DEVPOST](https://devpost.com/software/0012_social_distancing_72_abstand_wahren#updates)