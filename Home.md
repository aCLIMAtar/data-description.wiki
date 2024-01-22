Welcome to the data-description wiki, describing the variables used in adaptation.aclimatar.rg and accessible through the corresponding API.


| Indicator  | Variations | Description | Categories | Mother data set | API
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| precipitation_bsl | precipitation_fcr<br>precipitation_ftr  | Values for precipitation for each month of the year presented in (mm) in three groups: baseline, forecast and future. | nA | CHIRPS | YES |
| temperature_bsl | temperature_fcr<br>temperature_ftr  | Values for temperature for each month of the year presented in Celsius (°C), in three groups: baseline, forecast and future. | Minimum ; Average ; Maximum| CHIRTS | YES |
| evapotranspiration_bsl | evapotranspiration_fcr<br>evapotranspiration_ftr  | Shows how the distribution of dry and wet seasons has changed over time, from past to current to future distribution. We use the difference between precipitation and monthly potential evapotranspiration as a proxy.<br>PET-PREC - If Precipitation exceeds potential evapotranspiration the season is WET, if precipitation is less than potential evapotranspiration the season is DRY. Months with values within [-10;+10] are NEUTRAL. | Returns the following values:<br>1: Wet Season<br>0: Neutral<br>-1: Dry Season | CHIRPS, Global Aridity and PET Database | YES |
| climatic_suitability_past | climatic_suitability_ftr  | The climatic suitability is determined based on known locations for growing the specific crop in the country and the climatic indicators found at these locations, as well as values from the literature.<br><br> Please note: The climatic suitability/agro-climatic zones are country and crop specific and must not be compared across countries. | $$FROM HERE ON TO CONTINUE (coutnries): Minimum ; Average ; Maximum| CHIRTS | YES |
#(Still in draft mode)
