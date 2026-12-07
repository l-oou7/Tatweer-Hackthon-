# Tatweer-Hackthon-
Our platform is a WhatsApp assistant for Al Dhafra farmers facing salty wells. Send a photo of a salinity reading and get Arabic advice on watering, mixing well water, or salt-tolerant crops. Every reading feeds a live salinity map of the region.

The problem
Most of Abu Dhabi's groundwater goes to farms. One study found that agriculture in the emirate uses 71% of the groundwater, and 80% of that waters palm trees. 
core
The supply is running down. EAD studies show groundwater levels dropping by as much as five metres a year where farming is heaviest. 
gulfnews
In Liwa that water can't be refilled. Its aquifer holds fossil water left from the last Ice Age, about 10,000 years old. 
gulfnews
The water is also getting saltier. About 90% of Abu Dhabi's groundwater is saline, some of it up to eight times saltier than seawater. Watering with salty water pushes salt into the soil and slowly kills the palms. 
wikipedia
The main cause is how farms water. Many run their pumps on a fixed timer whatever the weather or the soil conditions. Researchers point to ending wasteful irrigation on farms as the fastest fix for the UAE's water shortage. 
gulfnews

So you'd be protecting Liwa's fossil groundwater and its date palms. The threats are overwatering and rising salinity.

The solution

A cheap sensor kit on each farm, linked to an assistant that speaks Arabic:

Sensors: an ESP32 board with a soil moisture probe at root depth, a salinity (EC) probe in the well water, and a temperature sensor.
Logic: it combines the soil readings with the weather forecast and works out how much water the palms actually need, then decides whether to water, skip or flush the salt out of the soil.
Alerts: WhatsApp messages or Arabic voice notes the farmer can act on, for example "Skip watering tonight: the soil is still wet" or "Your well water is getting saltier: switch to the other well or flush the soil this week." A relay can also open and close the valve automatically.
Regional map: anonymous salinity readings from many wells build a live salinity map of the region for EAD. That covers the "turn environmental data into action" idea in the brief.
