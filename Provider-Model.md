# HRR Infrastructure Provider Model

The broad set of deployment targets of the HRR project requires an adaptive strategy to leverage the full capabilities of our partners.

Delivering tailored low-surface area installations for secure computing installations, and stess-free packages for easy uptake for non-technical users, will require a variety of independent services, capabilities, and compliance.  These diverse requirements have been decomposed into a set of components to be delivered by various providers.  


***

### Provider components:

Each of these components will be delivered by different partners. These components will be delivered in isolation, and conjunction, depending on the goals and capabilities of that particular installation:  


![Provider model](https://raw.githubusercontent.com/hrrno/wp1/working/ProviderModel.png)
  

#### Authority

Data access and cryptography key management.

Concession and data disclosure control across data providers.  Access rights management and dataset publishing constraints.  This component handles data rights, default publishing standards for individual registries, and approved workflows for each data publisher. 

#### Security

Secure key exchange and logon management.

Remote access permissions, key management technology, and transmission requirements for secure HRR operations.  Long-term key storage, forward secrecy, and key recover-ability are key areas of focus.  Distributed data validation will 

#### Network

Remote logon, identity, and data transfer.

The network managing data exchange between partners, repositories, users, and data providers.  Includes the remote logon technology and standards, management of valid identities inside the network, and point-to-point transmission requirements.  

#### Platform

Private storage, network isolation, virtual machines, and transfer controls.

Physical computing power, operating systems and images, and storage space.  Secure installations for data management, data management operations, and long-term preservation will have stricter requirements in this component than repository and data publishing installations.


#### Data Manager

Generation and management of data sets for researchers and access enforcement.

Creating and generating research data sets, executing operations on them from the Authority component, and managing access throughout the research life-cycle.


#### Archives

Docs, tools, datasets, research outputs.

Repositories for research oriented tooling, workflows, metadata, and datasets.  The shared efforts of cross-project teams sharing resources and experience through sharing of non-sensitive and non-critical infrastructure.


#### Meta Data

Description, access rules.

Structural metadata and publication metadata for datasets and their underlying fields.  Integrated with access conditions, content descriptions, and data quality details/variable definitions from each data source.


#### Reasearcher Portal Integrations

Support systems for research portals.  Galaxy and others.

Tooling for online data analysis, project management, tool sharing, and competence transmission across institutions and projects.  [Science gateways](http://sciencegateways.org/what-is-a-science-gateway/) like [Galaxy](https://galaxyproject.org/), and other platform-sharing initiatives, will enable using best-of-breed online solutions while deepening connections to the broader global research community.  

Some gateway directories:  [XSEDE](https://www.xsede.org/web/guest/gateways-listing), [NERSC](http://portal.nersc.gov/), [Catania](http://www.catania-science-gateways.it/science-gateways)
