# Welcome to the npri-db wiki!

The wiki describes the attributes found in the Facilities and Places tables accessed through the `npri` package (TBD: other tables)

Where appropriate, it links to the NPRI data dictionary itself or to the corresponding SQL statement from which the attribute is calculated.

## Facilities - each row is a different NPRI-reporting facility (specifically, a different NPRI id)
### Time - attributes that describe a facility's operations over time
'ActiveYears': `str` - years facility made a report
'NumberOfActiveYears': `int` - count of active years
### Reports - attributes regarding the kinds of things reported in the current year (2022)
'NumberOfReports': `int` - count of reports facility made
'NumberOfSubstances' : `int` - count of different substances facility reported
'NumberOfMedia': `int` - count of different environments - air, land, water, etc. - the facility reported releasing to
'NumberOfMeasureMethods': `int` - count of different methods - e.g. modeling, direct measure - the facility reported
'NumberOfVOCs': `int` - count of VOC species facility reported (caveats)
'NumberOfPAHs': `int` - count of PAHs facility reported
'Substances': `str` - list of chemicals facility reported, separated by ;
'CAS': `str` - list of chemicals facility reported, separated by ;, indicated by Chemical Abstract Service number
### Substances - total amounts of Criteria Air Contaminants reported over different time frames
'Carbon monoxide - Most Recent',
'Sulphur dioxide - Most Recent',
'Ammonia (total) - Most Recent',
'PM10 - Particulate Matter <= 10 Micrometers - Most Recent',
'PM2.5 - Particulate Matter <= 2.5 Micrometers - Most Recent',
'Nitrogen oxides (expressed as nitrogen dioxide) - Most Recent',
'Volatile Organic Compounds (Total) - Most Recent',
'Carbon monoxide - Past 5 Years',
'Sulphur dioxide - Past 5 Years',
'Ammonia (total) - Past 5 Years',
'PM10 - Particulate Matter <= 10 Micrometers - Past 5 Years',
'PM2.5 - Particulate Matter <= 2.5 Micrometers - Past 5 Years',
'Nitrogen oxides (expressed as nitrogen dioxide) - Past 5 Years',
'Volatile Organic Compounds (Total) - Past 5 Years',
'Carbon monoxide - Past 15 Years', 'Sulphur dioxide - Past 15 Years',
'PM10 - Particulate Matter <= 10 Micrometers - Past 15 Years',
'PM2.5 - Particulate Matter <= 2.5 Micrometers - Past 15 Years',
'Nitrogen oxides (expressed as nitrogen dioxide) - Past 15 Years',
'Volatile Organic Compounds (Total) - Past 15 Years',
'Carbon monoxide - All Years', 'Sulphur dioxide - All Years',
'Ammonia (total) - All Years',
'PM10 - Particulate Matter <= 10 Micrometers - All Years',
'PM2.5 - Particulate Matter <= 2.5 Micrometers - All Years',
'Nitrogen oxides (expressed as nitrogen dioxide) - All Years',
'Volatile Organic Compounds (Total) - All Years', 
### Methods - how substances were disposed of (total amounts)
'On-site Disposal',
'Off-site Recycling', 
'Releases to Air',
'AIR_FLAG': `str` - Y/N if facility reported releasing to air at some point (or in 2022?)
'Off-site Transfers for Recycling',
'Off-site Transfers for Treatment Prior to Final Disposal',
'Releases to Land',
'Off-site Disposal',
'Releases to Water Bodies',
'Fugitive',
### CIMD scores
'median_instability_2021',
'median_dependency_2021',
'median_composition_2021',
'median_vulnerability_2021',
### Context
'ProvinceID',
'CensusSubdivisionID',
'EcozoneID',
'ForwardSortationArea',
'WaterSurveyID',
'QuebecWindsorCorridor',
'CompanyId',
'FacilityID',
'IdmId',
'CompanyName',
'TradeNameEN',
'TradeNameFR',
'BusinessNumber',
'DUNSNumber',
'MailingAddressID',
'Website',
'MostRecentYear',
'Owners',
'Addresses',
'NAICSPrimary',
'NAICSTitleEn',
'dauid',
'fac_dauid',
'Province',
'Dissemination area (DA) Population',
'Residential instability Quintiles',
'Residential instability Scores',
'Economic dependency Quintiles',
'Economic dependency Scores',
'Ethno-cultural composition Quintiles',
'Ethno-cultural composition Scores',
'Situational vulnerability Quintiles',
'Situational vulnerability Scores',
'OtherFacilitiesNearby5km',
'geometry'
