# HRR WP3 Functional Overlap

## Security areas in WP1

#### Researcher (Without Data)

- Encryption mechanisms for incoming data from insecure sources (snoball service)

#### Qualified Researcher 

- Preventing illicit data exports in unmonitored environments
- Secure login solution for international researchers (compatible with TSD?)
- Ensuring data recreatability
- Security implications of post-facto controll operations
- Security issues from user supplied tooling
- Security within the context of research gateway development environments (ie how serious an attack vector are the open source projects?)
- Secure data removal from media (snoball), and validation of data deletion in less secure environments
- Security implications of research lifecycle management within HPC environments as they translate to OAIS model systems

  
#### Data Delivery

- Sensitivity and competitiveness issues of exposing data delivery operations to partners
- Cryptography solutions for data transfer (forward secrecy and key management over time)
- Cryptography solution for physical media transfer (snowballing)
- Pseudonymization "tumbler" design
- Pseudonym key design
- Pseudonym tumbler GUID reuse guidelines

#### EUTRO

- Remote access from secure zones
- Consolidated sensitive data pools in tertiary systems (ie the line between efficiency and security within partner data stores)



#### Archive

- Re-initializing Docker Containers after long periods in secure environments
  - Recreating research vs releasing old viruses
- Stack infiltration detection: open source code in secure environments, monitoring, detecting, correcting
- Ensuring official data sets are not tampered with
  - Information: row, column, and table checksums
  - Database: columns not renamed, data not exported
    - (Enforce Postgres standards through IFF?)


#### Clinician

- Validation study information security between secure zones (FHI) and insecure zones (random clinical installations).
- Environment security issues with partner institutes
- End of life security issues with partner institutes


#### Metadata Management

- Shared logon considerations for IKT cooperation in Norway


#### Metadata repository

- Shared logon considerations on key IKT infrastructure for NSD projects in Norway

#### Tools and methodology repository

- Security implications of grassroots researcher development in:
  - HPC clusters
  - Hybrid clouds
  - Private, small scale, clouds

#### FHI Internal

- Security implications of inter secure-zone messaging
- Security considerations in 'hardening' electronic communications in the context of inter secure-zone communications
- Security considerations of performance optimization in inter secure-zone communications
- Security considerations around 'slusing' of communication messages
- Security considerations in 'hardening' messages that are sent via sluse

#### DIP

- Key management systems for data handlers, HSM and cloud integration



#### TSD

- Security considerations in creating micro-services within TSD

#### Private Cloud

- Security considerations in sensitive HPC environments with mutli-role workers

#### Secure remote logon

- Specification, detailed implementation guide, user documentation, and planning


#### Online research file ordering system

- Security issues within the context of distributed decision making within the decision making process governing sensitive data disclosure

#### Online data analysis for researchers

- Security implications of data transfer between TSD and HRR:IFF


#### Data security protocols for NIPH registries

- PIPE implementation review
- PIPE application within the norwegian sector (security threshholds, considerations)
- Pseudonym retrieval at scale over time in a security context
- Key retrieval at scale over time
- Distributed decision making implications on security
- Security considerations with pseudonimized and "isolated" information strands in large scale cold storage to provide deep backup facilities to the healthregistries
- Trust establishment algorithm review


#### Data registry linkage protocols

- Establishing validation routines for identity removal 
- Security routines to validate pre- and post transit data
- Key degredation and storage solutions
- 