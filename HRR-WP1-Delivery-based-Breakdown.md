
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

##### HRR

- WP3, WP4, WP8

##### FHI

- Analysis reports (Truc)
- Infrastructure
- Fag
- Data Administrators
- mMFR
- Single-sign-on/RegistryResearch
- Datatilsynet
- BI solution (possibly...)
- Sharepoint (likely)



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

Status: 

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

Plans:

- Submission for approval with infrastructure of cross-zone communication platform & related DevOps
- Deployment of a local service in secure zone
- Merging registry access platform with communication platform
- Integration with mMFR
- Deployment of basic web properties for iterative development and SEO
- Lightweight toolset for data editing through metadata backend
- Interactive editing of documentation live on technical information systems
- Integration of variable documentation with a per-field Q&A thread on RegistryResearch
- Two way communication with EUTRO


Responsibility:

- Technical: Aaron
- HRR Technical: respective work packages
- FHI: respective teams/divisions

Deadlines:

Awaiting finalization of outstanding points.
Approval from infrastructure and deployment in secure zone are a high, blocking, priority.



### #2: Code harmonization: ICD6-10 and registry

An attempt at code harmonization, avaiable as a seperate service, or individual published work.
The harmonization may become its own research project...

#### Delivery content

#### Dependencies

##### WP1

##### HRR

#### Plans, Deadlines, Responsibilities


### #3: Registry metadata available to researchers

Collected and generated metadata will be presented in the [Technical Information System](#technical-information-system), EUTRO, and directly available from the [Metadata Repository](#metadata-repository).

### #4: Secure remote logon

Logon to a secure facility, through FIEDE.

### #5: Online research file ordering system

Order access to files from multiple registries.  This service may be hosted on individual registry sites, a common portal, the [Technical Information System](#technical-information-system), or perhaps integrated with EUTRO or another partner facility.

### #6: Online data analysis for researchers pilot

Access to a secure computing resources and analysis tools.  Multiple research gateways could be relevant, tools and data from HRR should be available inside them.

### #7: Data security protocols for NIPH registries

Protocols governing the data security for the NIPH registries on the HRR infrastructure.  Best-of-breed solutions require pure pseudonymized operations and consistent data operations.  Information security, PIPE, and our concession framework will cooperate to ensure provable data security. 

### #8: Data registry linkage protocols

Protocols governing the linking of registers.  The concession framework will allow access management across multiple geographic registers.  Pure psuedonymized registers with appropriately detailed metadata, under the PIPE framework, will provide a clear framework for secure asynchronous linking.

### #9: Expand data quality and data documentation to all central registries

Expand the [Metadata Management](#metadata-management) system, or harvesting of data to the [Metadata Repository](#metadata-repository), so that all central registers can be represented in EUTRO and other repositories.

### #10: Common protocols for validation studies

Protocols for sharing validation studies across medical quality registers.  Leveraging concession and linking framework, along with PIPE, should provide a simplified mechanism to initiate validation studies.'
