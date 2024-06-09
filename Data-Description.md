This page describes the attributes found in the Facilities and Places tables accessed through the `npri` package (TBD: other tables)

Where appropriate, it links to the NPRI data dictionary itself or to the corresponding SQL statement from which the attribute is calculated.

~XXXXX~ indicates attributes to be deleted in future database updates.

## Facilities
Each row is a different NPRI-reporting facility (specifically, a different NPRI id)
### Time
Attributes that describe a facility's operations over time
* 'ActiveYears': `str` - years facility made a report. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L76)
* 'NumberOfActiveYears': `int` - count of active years. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L76)
### Reports
Attributes regarding the kinds of things reported in the current year (2022)
* 'NumberOfReports': `int` - count of reports facility made. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'NumberOfSubstances' : `int` - count of different substances facility reported. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'NumberOfMedia': `int` - count of different environments - air, land, water, etc. - the facility reported releasing to. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'NumberOfMeasureMethods': `int` - count of different methods - e.g. modeling, direct measure - the facility reported. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'NumberOfVOCs': `int` - count of VOC species facility reported (caveats). See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'NumberOfPAHs': `int` - count of PAHs facility reported. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'Substances': `str` - list of chemicals facility reported, separated by ;. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'CAS': `str` - list of chemicals facility reported, separated by ;, indicated by Chemical Abstract Service number. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L525)
* 'OtherFacilitiesNearby5km': `int` - count of other NPRI facilities within a 5km radius
### Substances
Total amounts of Criteria Air Contaminants reported over different time frames. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L90) for calculations. 
| Time   | Range                  |
|---------------|-----------------------|
| Most Recent   | 2022                  |
| Past 5 Years  | 2018-2022 (inclusive) |
| Past 15 Years | 2008-2022 (inclusive) |
| All Years     | 1993-2022             |
* 'Carbon monoxide - Most Recent',
* 'Sulphur dioxide - Most Recent',
* 'Ammonia (total) - Most Recent',
* 'PM10 - Particulate Matter <= 10 Micrometers - Most Recent',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Most Recent',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Most Recent',
* 'Volatile Organic Compounds (Total) - Most Recent',
* 'Carbon monoxide - Past 5 Years',
* 'Sulphur dioxide - Past 5 Years',
* 'Ammonia (total) - Past 5 Years',
* 'PM10 - Particulate Matter <= 10 Micrometers - Past 5 Years',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Past 5 Years',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Past 5 Years',
* 'Volatile Organic Compounds (Total) - Past 5 Years',
* 'Carbon monoxide - Past 15 Years', 'Sulphur dioxide - Past 15 Years',
* 'PM10 - Particulate Matter <= 10 Micrometers - Past 15 Years',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Past 15 Years',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Past 15 Years',
* 'Volatile Organic Compounds (Total) - Past 15 Years',
* 'Carbon monoxide - All Years', 'Sulphur dioxide - All Years',
* 'Ammonia (total) - All Years',
* 'PM10 - Particulate Matter <= 10 Micrometers - All Years',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - All Years',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - All Years',
* 'Volatile Organic Compounds (Total) - All Years', 
### Methods
How substances were disposed of. Total amounts, in tonnes, for 2022. See [NPRI data dictionary.](https://data-donnees.az.ec.gc.ca/data/substances/plansreports/reporting-facilities-pollutant-release-and-transfer-data/database-all-data-for-all-years/?lang=en)
* 'On-site Disposal': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247)
* 'Off-site Recycling': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247) 
* 'Releases to Air': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247)
* 'Off-site Transfers for Recycling': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247)
* 'Off-site Transfers for Treatment Prior to Final Disposal': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247)
* 'Releases to Land': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247)
* 'Off-site Disposal': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247)
* 'Releases to Water Bodies': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L247) 
* 'Fugitive': `float` - See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L261)
* 'AIR_FLAG': `str` - Y/N if facility reported releasing to air at some point in time. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L239)
### CIMD scores
See [here](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001) for more information about the CIMD. See [here](https://github.com/npri-tools/npri-db/blob/e771637458242af7efefacd578140313f0129270/npri_statements.sql#L322) for how scores were aggregated to buffers around NPRI facilities.  
* 'median_instability_2021': `float` - median Residential Instability index score (2021) for the dissemination areas that fall completely within a buffer of 5km radius around each NPRI facility
* 'median_dependency_2021': `float` - median Economic Dependency index score (2021) for the dissemination areas that fall completely within a buffer of 5km radius around each NPRI facility
* 'median_composition_2021': `float` - median Ethno-cultural Composition index score (2021) for the dissemination areas that fall completely within a buffer of 5km radius around each NPRI facility
* 'median_vulnerability_2021': `float` - median Situational Vulnerability index score (2021) for the dissemination areas that fall completely within a buffer of 5km radius around each NPRI facility
* 'Dissemination area (DA) Population': `int` - population of the dissemination area the facility resides in (Census 2021)
* 'Residential instability Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Residential instability Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Economic dependency Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Economic dependency Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Ethno-cultural composition Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Ethno-cultural composition Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Situational vulnerability Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Situational vulnerability Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
### Context
See [NPRI data dictionary](https://data-donnees.az.ec.gc.ca/data/substances/plansreports/reporting-facilities-pollutant-release-and-transfer-data/database-all-data-for-all-years/?lang=en) for many of these.
* 'ProvinceID': `int` - number representing different province/territories (e.g. Ontario = 9)
* 'CensusSubdivisionID',
* 'EcozoneID',
* 'ForwardSortationArea',
* 'WaterSurveyID',
* 'QuebecWindsorCorridor',
* ~'CompanyId',~
* ~'FacilityID',~
* ~'IdmId',~
* 'CompanyName',
* 'TradeNameEN',
* ~'TradeNameFR',~
* ~'BusinessNumber',~
* ~'DUNSNumber',~
* ~'MailingAddressID',~
* ~'Website',~
* 'MostRecentYear',
* 'Owners',
* ~'Addresses',~
* 'NAICSPrimary',
* 'NAICSTitleEn',
* 'dauid': `int` - the Census dissemination area the facility is within
* ~'fac_dauid',~
* ~'Province',~
### Spatial
* 'geometry': `WKT` - well-known text representation of the NPRI facility as a point

## Places
Each row is a different dissemination area
### Census context
* 'Province': `str` - name of province or territory (e.g. Ontario)
* 'Dissemination area (DA) Population': `int` - population of the dissemination area (Census 2021)
* 'Residential instability Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Residential instability Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Economic dependency Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Economic dependency Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Ethno-cultural composition Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Ethno-cultural composition Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Situational vulnerability Quintiles': `int` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
* 'Situational vulnerability Scores': `float` - see [CIMD](https://www150.statcan.gc.ca/n1/en/catalogue/452000012023001)
### Summarized releases
Sum total, in tonnes, of criteria air contaminant releases over a given timeframe from facilities within the borders of the dissemination area.
| Time   | Range                  |
|---------------|-----------------------|
| Most Recent   | 2022                  |
| Past 5 Years  | 2018-2022 (inclusive) |
| Past 15 Years | 2008-2022 (inclusive) |
| All Years     | 1993-2022             |
* 'Carbon monoxide - Most Recent',
* 'Sulphur dioxide - Most Recent', 'Ammonia (total) - Most Recent',
* 'PM10 - Particulate Matter <= 10 Micrometers - Most Recent',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Most Recent',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Most Recent',
* 'Volatile Organic Compounds (Total) - Most Recent',
* 'Releases to Air - Most Recent',
* 'Carbon monoxide - Past 5 Years',
* 'Sulphur dioxide - Past 5 Years', 'Ammonia (total) - Past 5 Years',
* 'PM10 - Particulate Matter <= 10 Micrometers - Past 5 Years',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Past 5 Years',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Past 5 Years',
* 'Volatile Organic Compounds (Total) - Past 5 Years',
* 'Carbon monoxide - Past 15 Years',
* 'Sulphur dioxide - Past 15 Years',
* 'Ammonia (total) - Past 15 Years',
* 'PM10 - Particulate Matter <= 10 Micrometers - Past 15 Years',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Past 15 Years',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Past 15 Years',
* 'Volatile Organic Compounds (Total) - Past 15 Years',
* 'Carbon monoxide - All Years', 'Sulphur dioxide - All Years',
* 'Ammonia (total) - All Years',
* 'PM10 - Particulate Matter <= 10 Micrometers - All Years',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - All Years',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - All Years',
* 'Volatile Organic Compounds (Total) - All Years',
* 'sum_years': `int` - total number of years all facilities have been active in this dissemination area (each facility's NumberOfActiveYears summed up)
* 'avg_years': `int` - sum_years divided by the number of facilities in the dissemination area
### Substances
These are counts of reports, substances, media, etc. from releases reported in 2022 by facilities in each DA
* 'NumberOfReports': `int` - count of reports facilities in this DA made
* 'NumberOfSubstances': `int` - count of different substances facilities in this DA reported
* 'NumberOfSubstances_Percentile': `float` - percentage rank of this DA in terms of NumberOfSubstances reported
* 'NumberOfMedia': `int` - count of different environments - air, land, water, etc. - facilities in this DA releasing to
* 'NumberOfMeasureMethods': `int` - count of different methods - e.g. modeling, direct measure - facilities in this DA reported
* 'NumberOfVOCs': `int` - count of VOC species facilities in this DA reported (caveats)
* 'NumberOfPAHs': `int` - count of PAHs facilities in this DA reported
* 'Substances': `str` - list of chemicals facilities in this DA, separated by ;
* 'CAS': `str` - list of chemicals facilities in this DA reported, separated by ;, indicated by Chemical Abstract Service number
* 'FacilitiesActiveIn1990s': `int` - count of facilities active (reporting at least once) in this DA 1993 through 1999
* 'FacilitiesActiveIn2000s': `int` - count of facilities active (reporting at least once) in this DA 2000 through 2009 
* 'FacilitiesActiveIn2010s': `int` - count of facilities active (reporting at least once) in this DA 2010 through 2019
* 'FacilitiesActiveIn2020s': `int` - count of facilities active (reporting at least once) in this DA 2020 through present
### Allocated releases
Reported criteria air contaminant releases from NPRI facilities allocated across DAs based on how much they overlap with a 5km buffer around each facility, such that a DA that is not home to any facility may still have emissions allocated to it if it falls within that buffer. The amount allocated is based on what portion of the 5km radius buffer the DA boundaries comprise (releases are allocated proportionately throughout the buffer)
* 'Carbon monoxide - Allocated',
* 'Sulphur dioxide - Allocated',
* 'Ammonia (total) - Allocated',
* 'PM10 - Particulate Matter <= 10 Micrometers - Allocated',
* 'PM2.5 - Particulate Matter <= 2.5 Micrometers - Allocated',
* 'Nitrogen oxides (expressed as nitrogen dioxide) - Allocated',
* 'Volatile Organic Compounds (Total) - Allocated',
* ~'ProvinceID',~
### Spatial
* 'geometry': `WKT` - well-known text representation of DA boundaries