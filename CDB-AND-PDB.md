 ******************************************************************** CDB & PDB **********************************************************************

CDB (Container Database):
A single physical database that contains multiple pluggable databases and manages system-level metadata.

PDB (Pluggable Database):
A logical, portable database inside a CDB that contains user data and application objects.

                                             Introduced in Oracle 12c
                                              One CDB → Multiple PDBs
Shared:
         Memory (SGA/PGA)
         Background processes
Separate:
          Data
          Schemas
          Users (local)

CDB$ROOT →                     Main container, stores system metadata, has common users
PDB$SEED →                     Read-only template, used to create new PDBs
User PDBs →                    Actual databases (HR, SALES), store user data


                                                       ********************ADVANTAGES********************

   Database consolidation
   Better resource utilization
   Easy cloning (fast PDB creation)
   Plug & unplug feature
   Patching at CDB level

******************************************************************IMPORTANT QUESTIONS******************************************************************

Q: Can PDB run independently?
✅ No, it must be inside a CDB

Q: What is PDB$SEED?
✅ Template used to create new PDBs

Q: Can we move PDB between CDBs?
✅ Yes (Unplug & Plug)

Q: Do PDBs share memory?
✅ Yes

Q: How to switch to PDB?

ALTER SESSION SET CONTAINER = pdb_name;