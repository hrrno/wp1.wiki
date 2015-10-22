## HRR & mMFR Integration

### pt1: Registry Documentation

Minor overlap (if mMFR will be generating variable documentation): 
- HRR will have export capabilities to create, or assist in creating, variable documentation.

### pt3: Metadata Publishing

Introducing new variables to other registers through HRR will require committing the new variable content and announcing when the variable will be "live" for data operations.

New variables can be introduced to HRR by:
- Custom export (register specific format)
- Document import (collaboration)
- Directly in EUTRO (email, remote desktop)
- Internal publishing web service
  - an internal OWIN web service fulfilling the [VariableUpdate](https://github.com/hrrno/datamunger/blob/develop/HrrDataMunger/MetaData.fs#L109) specification ([Person](https://github.com/hrrno/datamunger/blob/develop/HrrDataMunger/Shared.fs#L11))



### pt5:

MFR website: HRR will have components to assist in ordering research files and specific variables.

Data delivery of prepared datasets: PGP encryption and auto-slusing of completed data deliveries to TSD (evt LSP).  [Only relevant if mMFR is involved in data delivery]

Only relevant if mMFR is involved in utleveringsoppdrag:
- Notifying HRR of job processing.
- Processing HRR notifications of incoming jobs.


### pt7: Data Security

Expansion of MFR's identity solution (in abstract form), to the rest of central registers. HRR mandates pure pseudonym identity transactions and establishment.



### pt8: Data Registry Linkage

MFR's koblingstjeneste: strong overlap, but at different purposes.
HRR will supply a store of cross-register identities to enable linking and cross-register validation, allowing linking without the use of "koblingsfiler" and with point-to-point, party specific, encryption.





// Pseudonym IDs
