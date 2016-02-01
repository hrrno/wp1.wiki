## HRR Dependency Overview

![](https://github.com/hrrno/hrr/blob/master/dependency_specified.jpg)


## Deliverables

### #1: Improved data quality and data documentation reports for NIPH registries

Documentation to be created through the [Metadata Management](#metadata-management) system, documentation to be displayed through the [Technical Information System](#technical-information-system), content shared with EUTRO and NPR, content harvested from NIPH systems.

#### Delivery content

- Technical information systems: 
  - Variables
  - Coding
  - Researcher portal
- Metadata repository
- Document repository
- Integration with: Research portals
- Integration with: Analysis environments


#### Interfaces

##### WP1

- G1, G2, G3
- D2, D3, D5, D6, D9
- Single-sign-on/RegistryResearch

##### HRR

- WP3, WP4, WP8

##### FHI

- Analysis reports (Truc)
- Infrastructure
- Fag
- Data Administrators
- mMFR
- Datatilsynet
- BI solution (possibly...)
- Sharepoint (likely)
- Kunnskapssenteret



#### Dependencies


##### Technical

- Cross-platform database access (Oracle, SqlServer, Postgres)
- WP1 Documentation service
- WP1 Actor framework
- Cross-zone communication infrastructure
- Lab equipment


##### on WP1

- D3, D5, D6, D7

##### on HRR

- WP4: import format
- WP4: variable format
- WP8: variable format
- Data quality requirements 

##### on FHI

- Data analysis reports
- Data analysis report format
- Documentation "Translation"
- Variable content production
- Access to variable documentation
- Infrastructure approval & collaboration
- AppDev approval


##### from HRR

- WP4: communication bridge
- WP4: register access
- WP4: quality data
- WP4: documentation
- WP8: documentation

##### from mMFR

- Register access
- Metadata format
- Local webservice for publishing
  - Cross-zone communication infrastructure
  - Technical information systems


#### Plans, Responsibilities, Deadlines

**Status:**

- Collaborating with mMFR on documentation editing, storage, and retrieval
- Will investigate synergies with DIP (fall 2015)
- Document processing strategies (via templates or controls), and online editing will be favored
- Coordinated metadata format with EUTRO, mMFR, NPR
- Delivered a metadata backend to fulfill communication between WP1 and WP4
- Built a WP1 -> WP4 integration for metadata
- Have designed a WP4 -> WP1 integration for two-way communication with EUTRO
- Mapped functional demands of web properties
- Mapped deployment demands of web properties
- Demo of registry access platform
- Demo of basic variable site
- Demo of back-end management
- Landed a cross-zone communication infrastructure for mMFR -> WP1 communication
- Created a document based documentation harvester, eliminating the need for costly "hydration" of EUTRO

**Plans:**

- Submission for approval with infrastructure of cross-zone communication platform & related DevOps
- Deployment of a local service in secure zone
- Merging registry access platform with communication platform
- Integration with mMFR
- Deployment of basic web properties for iterative development and SEO
- Lightweight toolset for data editing through metadata backend
- Interactive editing of documentation live on technical information systems
- Integration of variable documentation with a per-field Q&A thread on RegistryResearch
- Two way communication with EUTRO


**Responsibility:**

- Technical: Aaron
- HRR Technical: respective work packages
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.

Approval from infrastructure and deployment in secure zone are high, blocking, priorities.










### #2: Code harmonization: ICD6-10 and registry formats

An attempt at code harmonization for ICD-5 to ICD-11, as well as custom registry formats, available as a separate service, or individual published work.

Completion of this deliverable likely involves a longer technical process to harvest and create the mapping(s), followed by an (open?), process lead by qualified personnel for improvement and long term maintenance.


#### Delivery content

- Historic coding conversion and validation
- Integrated cross-walks
- Technical information systems: 
  - Coding
  - Researcher portal
- Metadata repository
- Tool repository


#### Interfaces

##### WP1

- D1, D3
- Single-sign-on/RegistryResearch

##### HRR

- WP4 (peripherally), WP8 (marginally)

##### FHI

- mMFR
- Other registries with local coding systems
- Qualified research(ers), depending on approach



#### Dependencies


##### Technical

- Publishing structure
- Ontology management and comparison infrastructure


##### on WP1

- D3, D5, D6, D7


##### on FHI

- Raw data for comparison (may require approved research status)
- Analysis competence 
- Access to register data for validation (possibly as part of research)


#### Plans, Responsibilities, Deadlines

**Status:**

- Carried out analysis of possibilities and market-based solutions
- Have found historical copies of the ICD coding systems

**Plans:**


- OCR scanning of historical documents
- Comparison of coding systems against register content
- Create a probabilistic approach to harmonization (depending on credentials required)
  - Harvest underlying coding systems
  - Harvest used codes from registers for validation
  - Collect overlapping data from Norway to create "best guess" mappings
  - Internal quality assurance
  - Open and publish for improvement from researcher world wide


**Responsibility:**

- Technical: Aaron
- FHI, depending on approach: register workers, mMFR, qualified researchers/analysts 

**Deadlines:**

Awaiting finalization of outstanding points.

Harmonization of the ICD codes is less critical than establishing underlying infrastructure, so it has not been prioritized.  Lead times for requesting data access should be considered if a more "formal" research design is taken, or we are unable to fast-track data access requests.







### #3: Registry metadata available to researchers

Collected and generated metadata will be presented in the [Technical Information System](#technical-information-system), EUTRO, and directly available from the [Metadata Repository](#metadata-repository).  Tooling will allow the repository to be re-located to local machines, secure zones, hospitals, etc.


#### Delivery content

- Technical information systems: 
  - Variables
  - Coding
  - Researcher portal
  - Registry research portal
- EUTRO.no
- Metadata repository
- Document repository
- Integration with: EUTRO
- Integration with: Research portals
- Integration with: Analysis environments
- Integration with: Institutions, individuals, researchers


#### Interfaces

##### WP1

- G1, G2, G3
- D1, D2, D5, D6, D7, D8, D9
- Single-sign-on/RegistryResearch

##### HRR

- WP2, WP3, WP4, WP8

##### FHI

- IKT systems
- Infrastructure
- Fag
- Data Administrators
- Data analyse 
- Qualified researchers
- Kunnskapssenteret

##### Eksterne

- Researchers and research institutions
- Interested parties (clinics, etc)
- NFR: Norstore
- NFR: Crispin
- NFR: TSD
- NPR: Volven
- UiB: Multiple metadata projects
- Elixir: multiple projects
- Eustat: multiple projects



#### Dependencies


##### Technical

- Publishing platform
- Publishing targets defined & integrated
- Cross-platform database access (Oracle, SqlServer, Postgres)
- WP1 Documentation service 
- WP1 Actor framework
- Cross-zone communication infrastructure
- Lab equipment [_practical display and management, not functional_]


##### on WP1

- D5, D6, D7


##### on FHI

- Formal agreement on Metadata formats from fag
  - Economics and time have pushed us onto an approved "alternative approach" 
- Infrastructure approval & collaboration
- AppDev approval
- BI platform (possibly)
- MasterData solution (possibly)
- Kunnskapsenteret (possibly)


##### from HRR

- WP4: communication bridge
- WP4: register access
- WP4: quality data
- WP4: structural metadata
- WP8: structural metadata


#### Plans, Responsibilities, Deadlines

**Status:**

- Metadata format DSL constructed to minimize application development time
* International standards for metadata publishing identified and conditionally approved:
  * Metadata (core): Dublin Core ([ISO 15836](http://www.iso.org/iso/catalogue_detail.htm?csnumber=52142)), [Data Documentation Initiative (DDI-3.1, DDI-L & DDI-C)](http://www.ddialliance.org/)
  * Metadata (supplementary): [Norstore Metadata format](https://agora.uninett.no/documents/375288/1356920/Norstore+metadata+schema.pdf), [Generic Statistical Information Model (GSIM)](http://www1.unece.org/stat/platform/display/gsim/Generic+Statistical+Information+Model), Health Informatics Clinical Metadata (ISO 13119) if applicable
  * Repository (core): Metadata Registry Standard ('MDR', [ISO 11179](http://en.wikipedia.org/wiki/ISO/IEC_11179))
  * Open Data: EU backed, DCAT based [Data Catalog Interoperability](http://spec.dataportals.org/) 
  * Repository/Catalog Interoperability (supplementary): Directory Interchange Format ('DIF' [ISO 19115](http://www.iso.org/iso/iso_catalogue/catalogue_tc/catalogue_detail.htm?csnumber=53798)), [OAI-PMH](http://www.openarchives.org/OAI/openarchivesprotocol.html), and _possibly_ [METS](http://www.loc.gov/standards/mets/METSPrimerRevised.pdf) and/or [PREMIS](http://www.loc.gov/standards/premis/)
* [Norstore](https://www.norstore.no/services/archive) 's metadata format applied to the MFRs definition
* Structural information used to generate [baseline creation scripts](https://github.com/hrrno/metadata/tree/master/registries/mfr/data/structure)
- Basic repository published
- Structural scripts deployed
- Generated Norways first artificial register research database
* MetaData repository: https://github.com/hrrno/metadata
* Self-deploying framework demo: [install-metadata-webserver.fsx](https://github.com/hrrno/datamunger/blob/develop/Munger/Scripts/install-metadata-webserver.fsx)
- Published an online metadata backend
  - Integrated into EUTRO to provide lightweight tools to FHI and NPR employees
- Integrated MFR, DÅR, and NPRs data models into a cohesive solution
- Applied multi-model metadata collection to our metadata-backend
  - Integrated into the overall HRR design to relieve EUTRO of harmonization demands


**Plans:**

- Deployment of lightweight tools for editing and updating
- Integration into much of the tooling
- Format validation
- Comprehensive script creation after total import of FHI & NPR metadata
- Generation and sharing of a national pre-integrated research database
- Open processes around editing and updating based on Single-Sign-On: Folksonomies and internal coding systems (ref D1 & D2)
- Integration into the ontology motor to enable diff management
- Integration with Volven



**Responsibility:**

- Technical: Aaron
- HRR Technical: respective work packages
- FHI: respective teams/divisions


**Deadlines:**

Awaiting finalization of outstanding points, and previously approved approach.

Logical dependencies prioritize this item for WP1, WP4 and WP8.













### #4: Secure remote logon

Logon to a secure facility, likely through FIEDE.  Creation of this solution has been replaced with integration of a selected solution to enable a better customer experience through our file ordering portal (D5).
International researchers are a point of discussion, federated login solutions coming into FHI and coming from the Tryggve project may impact plans here.



#### Delivery content

- Integration into:
  - technical information systems as needed
  - health registry ordering sites 
  - data transmission system
- Solution for international researchers (if viable)
- Single-Sign-On for remote logon to systems beyond the analysis platforms


#### Interfaces

##### WP1

- G1, G2, G3
- D1, D2, D3, D5


##### HRR

- WP3, WP2, WP4, WP8

##### FHI

- Fag
- Data Administrators


#### Dependencies


##### Technical

- Single-sign-on/RegistryResearch
- Publishing platform targets defined and available
- Implementation details of logon solution for implementation

##### on HRR

- Login solution selection (FIEDE, probably)

##### on FHI

- AppDev approval & collaboration
- Infrastructure approval & collaboration
- Access to relevant web properties


##### from WP1

- D6


##### from HRR

- WP4: easily updated sensitivity information
- WP8: universally available categorization tools




#### Plans, Responsibilities, Deadlines

**Status:**

* FEIDE  is a national standard
* OpenID and Shibboleth are mature and in widespread use
* International federated logons are in the goals of the Tryggve project
* National infrastructure (ie TSD and/or LSP), will be used as a starting point

**Plans:**

- Integration of the logon solution into file ordering portals
- Integration of tools and content outside of analysis platforms with a RegistryResearch logon
- Detailing how International researchers are impacted by solution selection and analyzing alternatives
- Following Tryggve and FHIs federated solutions


**Responsibility:**

- Technical: Aaron
- Format selection & international perspective: SEV
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.

Lead times around integration may be quite large, early action on that front would be prudent.










### #5: Online research file ordering system

User-friendly access to ordering files from multiple registries, request management, status updates, data delivery, and backend support. This service will be hosted on individual registry sites as well as a common portal, and perhaps within EUTROs web displays.



#### Delivery content


- Integration with: 
  - Researcher portal
  - Registry portals
  - Analysis portal
- Technical information systems: 
  - Shared registry portal
  - Data ordering component(s)
  - DataUtlevering tools and support
- Secure zone data handling infrastructure
- Pseudonymization & identity framework
- Network Operations Control
- Data transmission framework
- Integrated ordering of TSD resources
- Credit card management


#### Interfaces

##### WP1

- G3
- D1, D2 (mild), D3, D4, D6, D7, D8, D9


##### HRR

- WP4 (likely: as a data subscriber)
- WP4 (possibly: as an integrated component)
- WP8 (likely: as an integrated component)
- WP8 (possibly: as an integrated component)

##### FHI


- Health registry sites
- Infrastructure
- AppDev
- Fag
- Data Administrators
- Data utlevering
- Data analyse
- IKT Systemer
- FHI tvers-register arbeid strategi

##### External

- NPR: registries
- NPR: fag
- NPR: infrastructure
- Datatilsynet
- REK (possibly)
- TSD


#### Dependencies


##### Technical

- Cross-platform database access (Oracle, SqlServer, Postgres)
- WP1 Documentation service
- WP1 Actor framework
- Cross-zone communication infrastructure
- Lab equipment
- Secure zone data handling infrastructure
- ProviderModel infrastructure validation
- Isolated network access

##### on WP1

- D1, D3, D6, D7


##### on FHI

- Design cooperation, general
- Rollout cooperation, general
- Data transmission implementation and operation, general
- Backend design cooperation
- Data utlevering: cooperation, testing, agreement
- Data utlevering: design, details, information
- Data utlevering: "filter" terms for ordering
- Data utlevering: integration with existing systems and routines
- Approved registry data access framework
- Infrastructure approval & collaboration
- AppDev approval
- Legal review of licensing



#### Plans, Responsibilities, Deadlines

**Status:**


- Primary design of key architectural challenges with data transmission and cross-registry installation done
* An online prototype interface for multiple registries has been constructed and is undergoing refinement
* Basic variable browser available
* Cross-browser metadata available
- Data transmission framework designed, capable of handling NPR (100GB+)


**Plans:**

* Tooling will be constructed so to maximize ease of integration in partner projects
- Submission for approval with infrastructure of cross-zone platform & related DevOps
- Submission for approval with NPR infrastructure of cross-zone platform & related DevOps
- Submission for approval from Datatilsynet of cross-zone platform & related DevOps
- Establishing a physical data transmission network in collaboration with DataUtlevering
- Integration of orders with backend systems
- Deployment of internal tools within secure zones
- Management of DataUtlevering scripts based on D2 and D3


**Responsibility:**

- Technical: Aaron
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.

Key functionality for overall project, core area affecting overall timeliness.  

Major, and delicate, approval chain between FHI, TSD, NPR, and Datatilsynet.  These activities are subsidized by the communication framework from D1, and D3.















### #6: Online data analysis for researchers pilot

Access to a secure computing resources and analysis tools.  Multiple research gateways are relevant, tools and data from HRR should be available inside them.

Infrastructure has been replaced by e-Infrastrucure.  Issues of disclosure, timeliness, access control, re-identification protection, tooling, customer support, data re-hydration, and data monitoring will be addressed by a point-to-point communication framework that connects the secure analysis environments with our observation and data distribution frameworks. Access to computing resources, data, tools, and lifecycle management will be accessible from a local administration portal.  Software licensing will be used to expand the legal purview of FHI against these deliveries.

Baseline requirements and standardization through container-based deployment, deployment of solutions with cost-free and happy licensing, and HRRs provider model will enable competing institutions to offer their own cloud-based analysis platforms and enable a cost-competitive landscape for researcher projects, while simultaneously allowing for strategic growth of NPR and FHI towards their futures as "kunnskapsentre".  This will address the growing need for "mixed" analysis environments where approved government employees use their specialized knowledge to assist external research groups in collective cost-saving exercises.

The primary goal is to give us a best-of-breed experience while leveraging established ecosystems and toolchains, removing artificial barriers between NPR, FHI, TSD, and other qualified installations.


#### Delivery content


- Analysis Management Portal
  - Reference implementation
  - FHI implementation
  - Customer support integration
- Secure environment data management system
- Secure environment data monitoring system



#### Interfaces

##### WP1

- D1, D3, D4, D5, D7, D8

##### HRR

- Primary project goals with the largest impact on costs and overall delivery to researchers
- WP3, WP4, WP8

##### FHI

- Infrastructure
- Data Administrators
- FHI skytjenesteprosjet: SSF
- FHI forskningsplass prosjket hos TSD
- FHI sitt skystrategi
- FHI sitt kunnskapsenter strategi
- Dataanalyse grupper


##### External

- Datatilsynet
- NPR


#### Dependencies


##### Technical

- Cross-platform database access (Oracle, SqlServer, Postgres)
- Cross-zone communication infrastructure
- Secure zone data handling infrastructure
- WP1 Documentation service
- WP1 Actor framework
- Lab equipment
- Cloud infrastructure (AWS)

##### on WP1

- D3, D5, D6, D7

##### on FHI

- Infrastructure approval & collaboration
- AppDev approval
- Cloud strategy coordination (later)


#### Plans, Responsibilities, Deadlines

**Status:**

* Multiple open source research portals have achieved maturity in various disciplines
  * These can be curated and pre-pared for researchers to use in various secure computing environments
  * They are supported by our deployment strategy
* Recreated TSD in the cloud, to enable solution testing
* Implemented a demo with TSDs supported Research Portal: [Galaxy](https://galaxyproject.org/)
* Created a basic on analysis tool integration and platform management demo
* Created a non-functional prototype of the Analysis Management Portal
- Created a validated and signed installation framework to address security review issues
- Created a computing capacity ordering platform for integration with TSD and other cloud providers
- Created an installation validation framework to enable/disable functionality in the Analysis Portal



**Plans:**

- Coordination of outstanding cloud projects
- Testing in "FHI Sky"
- Standardization based on multiple cloud providers
- Fleshing out the 
- Agreements with TSD for standardization, required changes, and functionality
- Two-way communication demo


**Responsibility:**

- Technical: Aaron
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.


Approval at the technical level for this point is dependent on earlier points in the project, but its delicate nature would urge early development.

Significant time should be set off for Datatilsynet and TSD negotiations, as well as integration into FHI operations.












### #7: Data security protocols for NIPH registries

Protocols governing the data security for the NIPH registries on the HRR infrastructure in the context of linkage, transfer, analysis, and lifecycle management.  Best-of-breed solutions require pure pseudonymized operations and consistent data operations in order to fulfil the main project goals.  

Information security, PIPE, and our concession framework will cooperate to ensure provable data security. The linking, manipulating, storage, and transfer of data across secure zones, onto NRC e-Infrastructure, and onto approved archive destinations will govern the security work of this deliverable.


#### Delivery content

- Security protocols 
- Encryption protocols
- Identity protocols
- Transfer protocols
- Archive protocols
- Secure deployment framework
  - Integration with: Research portals
  - Integration with: Analysis environments
  - Integration with: Communication framework
- Verification framework
  - Integration with: Research portals
  - Integration with: Analysis environments
  - Integration with: Communication framework



#### Interfaces

##### WP1

- G1, G2
- D1, D2, D3, D4, D5, D6, D8, D9, D10


##### HRR

- WP3, WP4, WP8

##### FHI

- Analysis reports (Truc)
- Infrastructure
- Fag
- Data Administrators
- Datatilsynet
- IKT system utviklere



#### Dependencies


##### Technical


- WP1 Documentation service
- WP1 Actor framework
- Mature technical design


##### on WP1

- Analysis & design of:
  - D1, D3, D4, D5, D6, D8, D9, D10


##### on HRR

- WP3: validation of protocol selection
- WP3: validation of identity management solution


##### on FHI

- Infrastructure approval of key elements
- AppDev approval


##### from HRR

- WP4: all communication
- WP8: all communication

##### from mMFR

- all communication

#### Plans, Responsibilities, Deadlines

**Status:**

* Pseudonymization, as a information security best practice, has been incorporated into the design of the mMFR
* At-rest and in-transit data security will see marginal improvements
* The secure [PIPE](http://academypublisher.com/jsw/vol03/no02/jsw03022332.pdf) model will be used as a data sharing and security model that supports privacy by design
  * Explicitly shared data subsets, multi-party consent, and shared cryptographic key management
  * A threshold scheme will be applied to data-sharing partners for key and data recoverability
  * Support for cross-register re-identification of data under strictly controlled conditions
* Retroactive data operations to protect data post-release are being considered
* Secure data transfer framework established
  * High volume data services identified and designed following the Open Science Foundations principles for next-gen research infrastructures 


**Plans:**

- Finalization of cross-registry "identity keys"
- Approval of key elements of HRR infrastructure
- Development of documentation services for standardization approval
- Deployment of auto-documentation for transparency and standardization
- Approval through Datatilsynet



**Responsibility:**

- Technical: Aaron
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.












### #8: Data registry linkage protocols

Protocols governing the linking of registers.  The concession framework will allow access management across multiple geographic registers.  Pure psuedonymized registers with appropriately detailed metadata, under the PIPE framework, will provide a clear framework for secure asynchronous linking.

Long-term storage, dispersed identities, complex pseudonym keys, and privacy by design are core components of secure auto-linking across registries.  Consideration has been paid to long-term data exchange with quality registers.


#### Delivery content

- Shared FHI baseline identity solution
- Distributed identity management platform
- Distributed identity tumbler
- Secure linkage areas
- Secure linkage description & documentation framework (possibly - depends on approval process)
- Technical information systems: 
  - Concession framework
  - Status managagement
  - Deployed content management
- Integration with: Research portals
- Integration with: Analysis environments
- Integration with: Healthregister sites (FHI and non-FHI)


#### Interfaces

##### WP1

- G1, G2, G3
- D1, D3, D4, D5, D6, D7, D10

##### HRR

- WP3, WP4

##### FHI

- Registry systems
- Infrastructure
- Fag (DataUtlevering)
- Data Administrators


##### External

- Datatilsynet
- NPR
- Helse SørVest
- Forsvarsdepart (?)



#### Dependencies


##### Technical

- Lab equipment
- Container based deployment platform
- Secure transmission solution
- Distributed secure database platform
- WP1 Documentation service
- WP1 Actor framework
- Cross-zone communication infrastructure



##### on WP1

- D3, D6, D7


##### on FHI

- Registry access
- Data Administrators
- Fag (Data utlevering)
- Infrastructure approval & collaboration
- AppDev approval


##### from HRR

- WP4: data subscription (possibly)



#### Plans, Responsibilities, Deadlines

**Status:**

* A secure linkage framework has been constructed
* Analysis of the architecture and solutions of industry leaders has been carried out 
* Tooling has been constructed to allow linkage across pseudonymized registers
* A key interface has been defined in mMFR allowing unified identity operations on central registries
  * pseudonymized identities can be retroavticely applied to pre-existing registries
* A cross-registry data transmission and manipulation framework created and deployed
 * Container based isolated runtime environments that offer secure data handling areas and varifiable infrastructure components
 * A cryptographically signed declarative infrastructure framework has been built for node verification
* Dynamic system-to-system, secure-zone to secure-zone, communication framework is nearing testing in FHIs secure environments
 


**Plans:**

- Finalize identity key solution
- Construct and deploy distributed identity platform
- Construct and deploy secure linkage area
- Display validation & conformance documentation
- Approval through FIH, NPR, Datatilsynet
- Consideration of a secure public private hybrid cloud infrastructure
- Consideration of unique archiving possibilities 
- Consideration of retroactive data management policies


**Responsibility:**

- Technical: Aaron
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.


Development of identity solutions and related network operations are time consuming, error prone, and unsuited to repeated mixing with other tasks.  Blocking of this critical area of development impacts the overall timeplan of the project, as well as gross strategic capability.











### #9: Expand data quality and data documentation to all central registries

Expand the [Metadata Management](#metadata-management) system, or harvesting of data to the [Metadata Repository](#metadata-repository), so that all central registers can be represented in EUTRO and other repositories.


#### Delivery content

- Expansion of data quality and reporting solutions to all central health registers


#### Interfaces

##### WP1

- G1, G2, G3
- D1, D3, D4, D5, D6, D7, D8
- Single-sign-on/RegistryResearch

##### HRR

- WP3, WP4, WP8

##### FHI

- Infrastructure
- Fag
- Data Administrators



#### Dependencies


##### Technical

- Mature and approved solutions from D1, D5, D6, D7, and D8


##### on WP1

- D1, D5, D6, D7, and D8 (logical, not functional)



##### on FHI

- Mature and approved solutions from D1, D5, D6, D7, and D8


##### from HRR

- WP4: data subscription



#### Plans, Responsibilities, Deadlines

**Status:**

* Metadata document formats of registry teams have been assesed 
* Tooling has been created to inject 'metadata' into (some of) those documents
* Document consumption has begun, metadata systems being expanded to handle coding as well
* DÅRs full metadata set has been consumed, coding incoming
* NPRs document format should allow for injestion of all their registries at the same time
* A key reusable shared solution has been identified which may provide a shared variable analysis platform (in R), for data analysts and fulfills key requests for data quality reports and ongoing upgrades from partner projects



**Plans:**

- Finalization of dependent deliveries in WP1
- Approval of solution for use with central registries and through Datatilsynet


**Responsibility:**

- Technical: Aaron


**Deadlines:**

Awaiting finalization of outstanding points.

Approval from infrastructure and deployment in secure zone are high, blocking, priorities.

















### #10: Common protocols for validation studies

Protocols for sharing validation studies across medical quality registers.  Leveraging concession and linking framework, along with PIPE, should provide a simplified mechanism to initiate validation studies.'

With a mature structure metadata framework, analysis reports, data collection, and secure communication framework this deliverable could take a generic cross-register form.  Alternatively this may be seen as a pure 'fag' task and has therefore been postponed until later analysis and framework maturity guide its completion.


#### Delivery content

- Technical information systems: 
  - Validation
  - Analysis Reports
- Integration with: File Ordering (possibly)
- Integration with: External secure environments


#### Interfaces

##### WP1

- G3
- D1, D2, D3, D4, D5, D6, D7, D8, D9
- Single-sign-on/RegistryResearch (possibly)

##### HRR

- WP3, WP4, WP8

##### FHI

- Analysis reports (Truc)
- Infrastructure
- Fag
- Data Administrators
- Datatilsynet



#### Dependencies


##### Technical

- Finalization of dependent deliveries in WP1


##### on WP1

- D1, D2, D3, D4, D5, D6, D7, D8, D9

##### on HRR

- All dependent deliveries to WP1

##### on FHI

- Approval of dependent deliveries of WP1


#### Plans, Responsibilities, Deadlines

**Status:**

* Protocol development is either a purely 'fagelig' task, or something solved much easier as HRR matures
 * Cross secure zone, standardized, data quality toolchains may provide a straightforward means of supporting all validation studies
* As such: pt 10 has been indefinitely postponed

**Plans:**

- Further maturation of related WP1 deliverables
- Review of task against framework and 'faglige' possibilities


**Responsibility:**

- Technical: Aaron
- HRR Technical: respective work packages
- FHI: respective teams/divisions

**Deadlines:**

Awaiting finalization of outstanding points.







