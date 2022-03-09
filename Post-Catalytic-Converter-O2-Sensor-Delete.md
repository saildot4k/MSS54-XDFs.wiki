> Post Cat O2 sensors are only used to determine CAT efficiency and health, removing the O2 sensors will only trigger DTCs and not the function of your ECU/ENGINE

Disable DTCs:

`39  Lambda Sensor Heater Post Cat Bank 1`

`40  Lambda Sensor Heater Post Cat Bank 2`

`87  Lambda Sensor Post Cat Bank 1`

`88  Lambda Sensor Post Cat Bank 2`

`92  Lambda Sensor Post Cat Bank 1 Voltage Monitoring`

`93  Lambda Sensor Post Cat Bank 2 Voltage Monitoring`

`178  Catalytic Converter Efficiency Bank 1`

`179  Catalytic Converter Efficiency Bank 2`

Disable Catalytic Converter Protection:
k_ti_f_kats_max: 1.35 (protection on) to 1.00 (protection off), disables fuel enrichment
Note can also set EGT thresholds to max if you want to totally disable it, but the neutral setting is good enough.
[NAM3Forum.com](https://nam3forum.com/forums/forum/special-interests/coding-tuning/131378-disable-cat-protection)