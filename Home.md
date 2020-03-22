We are part of the [#WirVsVirus](https://www.bundesregierung.de/breg-de/themen/coronavirus/wir-vs-virus-1731968) hackathon.

App Design v2 - (c) @Kathrin Koehler
<p align="center">
  <a href="https://raw.githubusercontent.com/WVV-0012-72/design/master/ui_design/v2/200321_social_distance_heatmap_V2.jpg">
    <img src="https://raw.githubusercontent.com/WVV-0012-72/design/master/ui_design/v2/200321_social_distance_heatmap_V2.jpg?raw=true" width="650"/>
  </a>
</p>

Wifi Acquisition Frontend, local monitoring - (c) @Ottmar Amann
<p align="center">
 <a href="https://raw.githubusercontent.com/WVV-0012-72/design/master/StayOrGo_fBoard.png">
  <img src="https://github.com/WVV-0012-72/design/blob/master/StayOrGo_fBoard.png?raw=true" width="650">
 </a>
</p>

# Vision
This project aims to create a population or crowd density measurement system that can be employed locally, e.g. within a large store, or regionally for e.g. a city's parks and squares.
This data, combined with thresholds for a maximum density/crowd size - e.g. maximum 100 people within a store -, can then be utilised for more efficient crowd control

Data collected and derived will be made available via graphical user interfaces and will be made available to downstream applications.

The system supports management and acquisition of population/crowd sized through multiple and diverse acquisition frontends, like dedicated monitoring WIFI access points that leverage the fact that nowadays nearly everyone is carrying a smartphone at all times.
Other acquisition frontends like bluetooth or a dedicated smartphone app are as conceivable, as the utilisation of anonymised cellphone data that may be provided by ISPs like Deutsche Telekom.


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

<p align="center">
  <img src="https://github.com/WVV-0012-72/design/blob/master/HL%20overview.png"/>
  <img src="https://github.com/WVV-0012-72/design/blob/master/tech%20overview.png"/>
</p>


## TBD
*Separate Repositories for the various architecture components (?)


## Resources
UI Designs: https://github.com/WVV-0012-72/design/tree/master/ui_design

* [#WirVsVirus](https://www.bundesregierung.de/breg-de/themen/coronavirus/wir-vs-virus-1731968)
* [Slack Channel](https://app.slack.com/client/T0104UWB020/C01053XDKMZ)
* [DEVPOST](https://devpost.com/software/0012_social_distancing_72_abstand_wahren#updates)