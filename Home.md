## Standardization
The following format is to be followed when naming any file in this repository:
`[countrycode]_[era]_[unit]_[camouflage]_[additionalInfo].sqf`
- The entire name should be in lower case for case sensitive searches. For compatability with Arma instances running on Linux.
- Whitespaces should not be used for the same reason as above.
- Keywords are to be delimited by an underscore `_`.

## Format and Syntax Description
### countrycode
`Country code` should use the [ISO 3166 Alpha 3](https://www.iban.com/country-codes) country codes to denote the loadout's country. If a country isn't listed in the ISO 3166 standard or if the loadout isn't linked to a particular country other short-format codes should be used. It is important however that these short-format codes do not match any existing country codes from ISO 3166 and thus when one is made it is important that the newly created code is checked against the ISO 3166 list. 
To create some early standardizations for missing codes I suggest the following to be standardized:
- **fic**: Fictional
- **irg**: Irregular
- **pmc**: Private Military Contractor

### era
The `era` would denote a time period for the loadout. It should be one of the following formats (where Y is year):
`YYYY`, `YYYY-YYYY`, `YYs`, `YYs-YYs`, `timeperiod` (e.g. coldwar) or `na` (for Not Applicable)

### unit
`Unit` is an optional parameter, the only requirements are that it is in lowercase. This keyword can be omitted if deemed unnecessary for describing the loadout or if it's not applicable.

### camouflage
is a mandatory parameter that describes the most prevalent camouflage of the loadout. The standardized codes are:
- **mixed:** used if there is no major camo pattern in every kit in the loadout file.
- **civ:** used if the loadout only has civilian clothing in it with minor appearances of camouflaged items.

Other camouflages are to be written in length (ie.: Flecktarn, Multicam). If the names are too long or have spaces in their name they are to be shortened to the most commonly used acronym for them _(ie.: Desert Nigth Camouflage --> DNC)_. 

### additionalinfo
`Additional Info` is an optional parameter, the only requirements are that it is in lowercase. This keyword can be omitted if deemed unnecessary for describing the loadout or if it's not applicable.

## File Structure
This structure is to be followed by any pull request submitted to this repository. Any pull request not following this standard will not be merged.
```
loadouts
├── [Country] (e.g. germany)
│   ├── loadout (contains all player loadouts)
│   │   ├── [Kosher Arsenal Loadout] (template file)
│   │   └── README.md (overview of loadouts, and relevant garage, logistics or ai templates)
│   ├── garage
│   │   ├── [Kosher Garage Loadout] (template file)
│   │   └── README.md (overview of loadouts, and relevant garage, logistics or ai templates)
│   ├── logistics
│   │   ├── [Logistics Template] (template file)
│   │   └── README.md (overview of loadouts, and relevant garage, logistics or ai templates)
│   └── ai
│       ├── [Kosher AI Loadout] (template file)
│       └── README.md (overview of loadouts, and relevant garage, logistics or ai templates)
└── README.md (for documentation of this directory)
```

The README in the `loadouts` directory is mainly for creating a route selection for users. So they can navigate through the repository using links in the readme files. Additionally this can be used for documentation of the directory structure or file structure.

The README inside the `sub-directories` of the `Country` directories serve to list each of the files, information about the files, relevant or associated templates (garage, logistics or AI) and a direct download link of the files. This works into the navigation system described above making it easier for the standard user to more easily find what they are searching for.

## Role Variables
These are the standard role variables that should be used when contributing to this repository. This is not a standard for CMF3, only for this repository.
 
| **Role**               |**Variable**|
|------------------------|--------|
| Rifleman               | RFL    |
| Squad Leader           | SL     |
| Medic                  | MED    |
| Autorifleman           | AR     |
| Grenadier              | GRD    |
| Medium Machinegunner   | MMG    |
| Heavy Machinegunner    | HMG    |
| Light Anti-Tank        | LAT    |
| Medium Anti-Tank       | MAT    |
| Heavy Anti-Tank        | HAT    |
| Designated Marksman    | DMR    |
| Engineer               | ENG    |
| Crewman                | CRW    |
| Sniper                 | SNIPER |
| JTAC                   | JTAC   |
| Forward Air Controller | FAC    |
| UAV/Drone Operator     | UAV    |
| Fixed Wing Pilot       | FPLT   |
| Rotary Wing Pilot      | RPLT   |
