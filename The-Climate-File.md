# The header 

CitySim needs a .cli file that contains all weather and climate data. You can find this data on the [Meteonorm](https://meteonorm.com/) website. If your .cli file does not contain the field topology, you will need to provide CitySim with a .hor file that investigates the far field obstruction of the skyline. You can also create a .hor file with the help of Meteonorm.
Each Climate File (.cli format) starts with a header that contains the city, and its geographical position. To provide you with the necessary information to create a .cli file, consult the city in which you want to carry out your study or contact a weather station.

### Example 

```XML
Basel 47.55,7.583,316,1
```

It defines Basel’s latitude, longitude, altitude and meridian (in hours positive in the east direction). 

## The meteorological data 

Each Climate File contains meteorological data for a year, organized by day, month and hours. It comprises the following information: 

|    |      name     |  units |
|----------|:-------------:|------:|
| d |  day |  |
| m |    month   |    |
| h | hour |     |
| G Dh | Diffuse horizontal irradiance |    W/m2 |
| G Bh | Beam normal irradiance  |    W/m2 |
| Ta | Air temperature |    °C |
| Ts | Soil Temperature |    °C |
| FF | Wind speed |    m/s |
| DD | Wind Direction |    ° |
| RH | Relative Humidity |    % |
| RR | Precipitation |    mm |
| N | Nebulosity |    Octas |

The azimuth for the Wind direction are given as °North clockwise. 

Your .cli file must be coded as a table. 

### Example

 ![](https://github.com/GuillaumeDeterville/monsiteweb/blob/main/example%20climate.png)






