Welcome to the data-description wiki, describing the variables used in adaptation.aclimatar.org and accessible through the corresponding API.

# FOR: aCLIMAtar- AFRICA
Version: 20230118 - V0.1

*Description: All data is in table format with xy coordinates and can be converted in raster format if needed.*
**Depending on the size of your screen, you may need to scroll left/right to see all columns of the table.**
Indicator | Variations | Description | Categories | Mother data set | Comment | API?
-- | -- | -- | -- | -- | -- | --
precipitation_bsl | precipitation_fcr<br> precipitation_ftr | Values for precipitation for each month of the year presented in (mm) in three groups: baseline, forecast and future. | nA | CHIRPS | nA | YES
temperature_bsl | temperature_fcr<br> temperature_ftr | Values for temperature for each month of the year presented in Celsius (°C), in three groups: baseline, forecast and future. | - Minimum<br> - Average<br> - Maximum | CHIRTS | nA | YES
temp_dfm | nA | Calculated temperature difference between temperature_ftr and temperature_bsl. Differences within one STDV of 0 are classified as neutral. | - Warmer<br> - Neutral<br> - Cooler | *calculated* | *(STDV calculated as ‘global’ in the known locations for the crop in the country.)* | NO
evapotranspiration_bsl | evapotranspiration_fcr<br> evapotranspiration_ftr | Shows how the distribution of dry and wet seasons has changed over time, from past to current to future distribution. We use the difference between precipitation and monthly potential evapotranspiration as a proxy.<br> <br> PET-PREC - If Precipitation exceeds potential evapotranspiration the season is WET, if precipitation is less than potential evapotranspiration the season is DRY. Months with values within [-10;+10] are NEUTRAL. | Returns the following values:<br> Wet Season = 1<br> Neutral = 0<br> Dry Season = -1 | CHIRPS<br> <br> Global Aridity and PET Database | nA | YES
climatic_suitability_past | climatic_suitability_ftr | The climatic suitability is determined based on known locations for growing the specific crop in the country and the climatic indicators found at these locations, as well as values from the literature. | Ghana (cocoa):<br> - Type 1<br> - Type 2<br> - Type 3<br> - Type 4<br> <br> Côte d'Ivoire (cocoa):<br> - Hot and Wet<br> - Hot and Dry<br> - Cool and Moist<br> - Cool with long dry season<br> <br> Cameroon/ Nigeria (cocoa):<br> - Hot and Very Wet<br> - Moderate and Very dry<br> - Cool and Wet<br> - Very cold and Dry<br> <br> Uganda/ Kenya (coffee):<br> - Suitable for C. arabica<br> - Suitable for C. robusta<br> <br> Uganda/ Kenya (tea):<br> - Suitable for Tea Farming<br> <br> Additionally, for all countries:<br> - Mixed Zones<br> - Zones with limitations<br> - Unsuitable | main dataset: WorldClim | *Please note: The climatic suitability/agro-climatic zones are country and crop specific and must not be compared across countries.<br> <br> For further documentation on the mother data used and the methodology applied see the following examples for selected countries and crops:<br> <br> For CdI (cocoa) see: Schroth et al. (2016).<br> <br> For Ghana (cocoa) see: Bunn et al. (2019).<br> <br> For tea based on the methodology described in Bartling et al. (2017) for Malawi.<br> <br> For coffee see: Bunn et al. (2015).* | YES
impact_gradient | nA | The climate change impact gradient for a specific area indicates the potential climate change impact on its cultivation in this area. | - Incremental adaptation<br> - Systemic adaptation<br> - Transformational adaptation<br> - Not suitable<br> - Opportunity zones | *Calculated based on the change from climatic_suitability_past to climatic_suitability_ftr .* | *See Bunn et al. (2019) for a detailed description of the methodology.* | YES
practice_recommendations | nA | A list of suggested practices that are filtered and prioritized according to your adaptation zone and climate hazards. | Grouped together according to priority : <br> Not recommended = 0<br> Further practices = 1<br> Priority = 2<br> High Priority = 3 | nA | nA | YES
farmer_levels | nA | Farmer level makes reference to the level of resource endowment and/or knowledge and experience necessary to implement the practice . Higher farmer levels often allow for more detailed tips and more complex implementations, offering additional benefits. | Cocoa:<br> - Mimimum<br> - Bronce<br> - Silver<br> - Gold<br> <br> Coffee/ Tea:<br> - Basic<br> - Advanced<br> - Pro | nA | nA | YES
heat_bsl | heat_ftr | [crop] adjusted NTx35: Heat stress for crops<br> <br> Corresponding thresholds of percentiles are 0 - 50% (low); 51-75% (medium); > 75% (high)<br> (percentiles calculated taking the base value of the climate hazard indicator in the known locations for the crop in each country). | Low = 1<br> Medium = 2<br> High = 3 | Adaptation Atlas<br> <br> Curateted GPS location dataset for crop of interest | *Please note: This indicator is crop refined based on the climates of a sample of known locations where the crop is farmed in the country. Therefore, values are crop and country specific.* | YES
drought_tai_bsl | drought_tai_ftr | [crop] adjusted TAI: Thornwaite Aridity Index<br> <br> Corresponding thresholds of percentiles are 0 - 50% (low); 51-75% (medium); > 75% (high)<br> (percentiles calculated taking the base value of the climate hazard indicator in the known locations for the crop in each country). | Low = 1 <br> Medium = 2<br> High = 3 | Adaptation Atlas<br> <br> <br> Curateted GPS location dataset for crop of interest | *Please note: This indicator is crop refined based on the climates of known locations where the crop is farmed in the country. Therefore, values are crop and country specific.* | YES
heavy_rain_bsl | heavy_rain_ftr | [crop] adjusted NDWL0 = Number of water logging days<br> <br> Corresponding thresholds of percentiles are 0 - 50% (low); 51-75% (medium); > 75% (high)<br> (percentiles calculated taking the base value of the climate hazard indicator in the known locations for the crop in each country). | Low = 1<br> Medium = 2<br> High = 3 | Adaptation Atlas<br> <br> Curateted GPS location dataset for crop of interest | *Please note: This indicator is crop refined based on the climates of known locations where the crop is farmed in the country. Therefore, values are crop and country specific.* | YES
drought_ndd_bsl | drought_ndd__ftr | [crop] adjusted NDD = Number of Drought Days<br> <br> Corresponding thresholds of percentiles are 0 - 50% (low); 51-75% (medium); > 75% (high)<br> (percentiles calculated taking the base value of the climate hazard indicator in the known locations for the crop in each country). | Low = 1<br> Medium = 2<br> High = 3 | Adaptation Atlas<br> <br> GPS locations of crop of interest (UTZ cooperative dataset) | *Please note: This indicator is crop refined based on the climates of known locations where the crop is farmed in the country. Therefore, values are crop and country specific.* | NO
human_bsl | human_ftr | HSH = Human Heat Stress | Low = 1<br> Medium = 2<br> High = 3<br> Very high = 4 | Adaptation Atlas | nA | YES

The table always lists the ‘earliest time period', duplicates are then listed as ‘variations’.

***Depending on the ‘mother data set’, different time horizons apply:***

Mother data set | bsl (‘past’) | frc (‘current’) | ftr (‘future’) | for projection: IPCC Scenario used
-- | -- | -- | -- | --
CHIRPS (https://www.chc.ucsb.edu/data/chirps ) | 1990-2022 | 2023-2025 | 2026-2055 | CMIP6: SSP 5-5.85
CHIRTS (https://www.chc.ucsb.edu/data/chirtsdaily ) | 1995-2014 | 2023-2025 | 2026-2055 | CMIP6: SSP 5-5.85
Global Aridity and PET Database (https://csidotinfo.wordpress.com/data/global-aridity-and-pet-database/ ) | 1950-2000 | nA | nA | nA
Adaptation Atlas (https://adaptationatlas.cgiar.org/catalog ) | 1995-2014 | nA | 2026-2055 | CMIP6: SSP 5-5.85
WorldClim (https://www.worldclim.org/ ) | 1970-2000 |   | 2020-2049 & 2040-2069 | Cocoa & coffee: CMIP5: RCP 6.0 <br> tea: CMIP6: SSP 3-7.0
Curateted GPS location dataset for crop of interest*for cocoa in Ghana: see also Bunn et al. (2019)* | nA | nA | nA | nA


### Bibliography:

Bartling, M., Bunn, C., Castro, F., & Walz, H. (2017, 20-22 September). Identification of Suitable Tea Growing Areas in Malawi under Climate Change Scenarios. Tropentag, Bonn. [https://www.tropentag.de/2017/abstracts/links/Bartling_26oQhyNp.pdf ](https://www.tropentag.de/2017/abstracts/links/Bartling_26oQhyNp.pdf )

Bunn, C., Läderach, P., Pérez Jimenez, J. G., Montagnon, C., & Schilling, T. (2015). Multiclass classification of agro-ecological zones for Arabica coffee: an improved understanding of the impacts of climate change. PLoS One, 10(10), e0140490. [https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0140490 ](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0140490 )

Bunn, C., Läderach, P., Quaye, A., Muilerman, S., Noponen, M. R., & Lundy, M. (2019). Recommendation domains to scale out climate change adaptation in cocoa production in Ghana. Climate Services, 16, 100123. [https://www.sciencedirect.com/science/article/pii/S2405880719300640](https://www.sciencedirect.com/science/article/pii/S2405880719300640) 

Schroth, G., Läderach, P., Martinez-Valle, A. I., Bunn, C., & Jassogne, L. (2016). Vulnerability to climate change of cocoa in West Africa: Patterns, opportunities and limits to adaptation. Science of the Total Environment, 556, 231-241. [https://doi.org/10.1016/j.scitotenv.2016.03.024 ](https://doi.org/10.1016/j.scitotenv.2016.03.024 )


