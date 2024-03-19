The CMECS Catalog follows recommended practices from https://semver.org/

For CMECS:
- MAJOR versions assigned for the first published release and for completely-reviewed and updated releases (corresponds to FGDC recommended 5-year review cycle, requires external peer review). 
  - 1.0.0 is the CMECS Catalog database (cmecs4.accdb) representation of FGDC-STD-018-2012, aka, original CMECS
    - The contents of the database were exported to Google Sheets. Minor corrections (typos, inconsistent style, omitted units) were made, using the FGDC-STD-018-2012 as the definitive source for accuracy checks.
    - Google Sheets content was converted to interim Microsoft Excel, csv, and tsv formats for webtool and ontology development 
  - 2.0.0 will be the version that has undergone the first complete review of all settings, components, and modifiers, including editorial changes and guidance additions.
    - This review is underway but not yet completed
  - 3.0.0 will be the version that has undergone the second complete review of all settings, components, and modifiers, including editorial changes and guidance additions.
    - This review cycle will not be initiated for several years
  - MINOR versions assigned for releases that include changes to one or many units, unit additions and deprecations, changes to the framework (corresponds to changes that require internal IG review or external peer review). 
    - These changes can be adopted and released at any time and do not have to conform to any specific cycle, but efforts will be made to compile incremental changes into as few releases as possible. 
    - 1.1.0 will be the release that contains the changes proposed by the Substrate Work Group, including multiple changes to units and hierarchy, unit additions, unit deprecations, added annotations.
  - 1.2.0 will be the release that contains the changes proposed by the Biotic Work Group, including multiple changes to units and hierarchy, unit additions, unit deprecations, added annotations.
  - 1.3.0 will be the release that contains the changes proposed by the Geoform Work Group, including multiple changes to units and hierarchy, unit additions, unit deprecations, added annotations.
  - 1.4.0 et al- TBD, but may be used for
    - Aquatic or Biogeographic Setting revisions (although none are planned at the moment)
    - Future additions or simple changes of one to several units that occur outside of a MAJOR review cycle (corresponds to changes that require internal IG review or external peer review).
- PATCH versions will be assigned to releases that include editorial corrections, new or revised guidance or other annotation information but DO NOT include changes to units or hierarchy (corresponds to changes that require internal IG review only). For example:
  - 2.0.1 would be assigned to a release that includes only editorial corrections or new annotations, etc.  



