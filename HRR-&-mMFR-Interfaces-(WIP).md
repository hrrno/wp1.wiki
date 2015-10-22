## HRR & mMFR Integration

### pt1: [Registry Documentation](https://github.com/hrrno/wp1/wiki/Functional-Overview#1-improved-data-quality-and-data-documentation-reports-for-niph-registries)

Improved documentation for central health registries for variables, data, and data quality.

Minor overlap (if mMFR will be generating variable documentation): 
- HRR will have export capabilities to create, or assist in creating, variable documentation

Minor contact:
- Capture data quality attributes from MFRs utlevering database

### pt2: [Code harmonization](https://github.com/hrrno/wp1/wiki/Functional-Overview#2-code-harmonization-icd6-10-and-registry)

Unifying existing coding systems (ICD6,7,8,9,10,11).
Strong overlap, but both projects will share directly in improvements in this (challenging), area.

### pt3: [Metadata Publishing](https://github.com/hrrno/wp1/wiki/Functional-Overview#3-registry-metadata-available-to-researchers)

HRR allows data producers to announce and publish new variables to the network.

Introducing new variables to other registers through HRR will require committing the new variable content and announcing when the variable will be "live" for data operations.

New variables can be introduced to HRR by:
- Custom export (register specific format)
- Document import (collaboration)
- Directly in EUTRO (email, remote desktop)
- Internal publishing web service
  - an internal OWIN web service fulfilling the [VariableUpdate](https://github.com/hrrno/datamunger/blob/develop/HrrDataMunger/MetaData.fs#L109) specification ([Person](https://github.com/hrrno/datamunger/blob/develop/HrrDataMunger/Shared.fs#L11)), and a choice of feeding codework directly along with the variable, or a secondary publish operation

Strong overlap with mMFR: variable generation and documentation routines.  The information required for metadata operations is defined by the [VariableUpdate](https://github.com/hrrno/datamunger/blob/develop/HrrDataMunger/MetaData.fs#L109), [Sensitivity](https://github.com/hrrno/datamunger/blob/develop/HrrDataMunger/MetaData.fs#L98) information is likely to be unique.


### pt5: [Research File Ordering](https://github.com/hrrno/wp1/wiki/Functional-Overview#5-online-research-file-ordering-system)

HRR will provide facilities to order data files across multiple registers at the same time, with integrated sensitivity information.

MFR website: HRR will have components to assist in ordering research files and specific variables.

Data delivery of prepared datasets: PGP encryption and auto-slusing of completed data deliveries to TSD (evt LSP).  [Only relevant if mMFR is involved in data delivery]

Only relevant if mMFR is involved in utleveringsoppdrag:
- Notifying HRR of job processing.
- Processing HRR notifications of incoming jobs.


### pt7: [Data Security](https://github.com/hrrno/wp1/wiki/Functional-Overview#7-data-security-protocols-for-niph-registries)

HRR has established data security protocols for cross-register data operations.

HRR will ensure the expansion of MFR's identity solution (in abstract form), to the rest of central registers. HRRs data security mandates pure pseudonym identity transactions and establishment.  HRR data security also mandates party-to-party PGP encryption for data in transfer.  These facilities are handled by the register specific HRR installations, integrated with data delivery business functions.

Overlap: strong, but already accounted for in mMFRs base design.


### pt8: [Data Registry Linkage](https://github.com/hrrno/wp1/wiki/Functional-Overview#8-data-registry-linkage-protocols)

HRR will provide services, tools, and local identity stores to enable cross-register data operations (queries, linking, validation, 

MFR's koblingstjeneste: strong overlap, but of services with different purposes.

HRR will supply a store of cross-register identities to enable linking and cross-register validation, allowing linking without the use of "koblingsfiler" and with point-to-point, party specific, encryption.  It will also provide a 'sluse'/publishing service to move encrypted data files to secure data handling facilities.  Strong overlap, depending on mMFRs plans for kobling.



