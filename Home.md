**Welcome to the run_jensen wiki!**

For now, this is just a terse summary of the code versions.

**v0.2.1-nodist:** Fixes commandline `--EXEC` bug.

**v0.2.0-nodist:** Implements computing of each given diatomic multiplicity from all higher-spin reference wavefunctions. Major bug in commandline `--EXEC` handling; use `v0.2.1-nodist` instead.

**v0.1.0-nodist:** Decently robust execution. Hard-coded `max_mult` for any given species. Only the broken-symmetry solution is computed; no checks for whether any 'conventional' wavefunctions are lower-energy than the BS ones.
