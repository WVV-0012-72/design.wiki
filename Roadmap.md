For industrialisation there are a number of options and tasks: 

# Web Application
HTML5 based mobile application for IoS and Android and PC based browsers
* Integration of a mapping tool eg GoogleMaps
* Should be simple and lightweight so that older devices and people without a Smart Phone are not excluded. 
* as far as possible the a**pp should not require a high level of literacy**
* **multi-language support should be built in** for at least English, German, Turkish, Russian French and Spanish. Language support should be baked in, retro fitting does not work. 
* A nice to have would be a whitelabel App that enterprises, governments or NGO's can rebrand it eg: 
Superbrand.StayOrGo

# API -ification 
While Stay or Go provides an own App it is a public service as such other users should be able to access the system and develop their own apps. An API and with key based authentication will be provided to trusted parties. 

# Managing support and Maintenance costs
API -usage and whitelabel app usage could be in exchange for a nominal donation. 
**NOTE**: this is a public service app so data monetisation of users would not be supported

# Backend Integration Enterprise Network Management Systems
For the backend collection of data from network management systems of the owners of the endpoints that are interesting for Social Distancing (supermarkets, Pharmacies). All that is required is: 
* a stream or feed of the number of connections to the VPN endpoints, can be from a url or sent as flat file
* a list of the endpoints and there addresses or GPS coordinates, this can be static

Source systems could be: 
* Splunk
* Nagios
* Netcool
* HPOV
* TeMIP
* InfoVista

# Carrier grade passive probe systems & carrier grade resource management platforms
In order to manage networks effectively telco providers have to collect performance and signalling transaction data. This data can provide 'occupancy' statistics for network nodes: 2,3 & 4G. 
* Network Resource Performance Management can provide Occupancy statistics for a Cell panel. 
* Passive Probes are fine grade but near real time. Location update or APN events can be used to infer position. 

Source systems: 
Passive Probe among others: 
* Viavi
* Netscout
* Anritsu Masterclaw
* JDSU
* Tektronix

Resource Performance Management: 
* Netcool
* MyCom OSI
* TEOCO 
* HPOVO 
* InfoVista

# Scaling the backend
In order to scale the design to a potentially massive workload (complete EU level). 
* Use Kafka - Split incoming data into topics that can be split and combined based on geography. This layering allows separate DB's to be created that can be geography-specific. 
* If DBs are hosted on cloud these can be split into Write masters and read copies so that downstream system reads do not impact the write speeds of the core databases. 
[Kafka based backend processing concept](https://github.com/WVV-0012-72/design/blob/master/Dataprocessing.png)

# Backend for Frontend
components can be hosted on Cloud and load balanced based on policy (AWS support a variety of application load balancing policies). 

# Managing User data
* There is no need for the app to monitor or store user data. 
* The application is for public service usage not commercial exploitation because of this only essential data should be recorded. 

