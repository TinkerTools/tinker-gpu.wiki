# Progress Labels
   - :heavy_check_mark: Completed
   - :speech_balloon: In Progress
   - :pause_button: On Hold
   - :white_large_square: Not Started
   - :bulb: Note
   - :warning: Warning

# Programs
   - [x] analyze
      - [x] Total Potential Energy and its Components [E]
      - [ ] Electrostatic Moments and Principle Axes [M]
      - [x] Internal Virial, dE/dV Values & Pressure [V]
   - [x] dynamic
   - [x] minimize
   - [x] testgrad
      - [x] total analytical gradient

# Potential Energy Terms
**Van der Waals**
   - [x] Lennard-Jones 12-6
      - [x] CUDA
      - [x] OpenACC
   - [x] Halgren Buffered 14-7
      - [x] CUDA
      - [x] OpenACC

:bulb:
   - CHARMM's special LJ 1-4 pair has been implemented.
   - The hydrogen reduction mechanism is only used in Halgren Buffered 14-7 potential.

**Electrostatics**
   - Permanent Quadrupole 
      - [x] Non-EWALD
         - [x] CUDA
         - [x] OpenACC
      - [x] PME
         - [x] CUDA (real space)
         - [x] OpenACC
   - AMOEBA Polarization (Thole)
      - [x] Non-EWALD
         - [x] CUDA
         - [x] OpenACC
      - [x] PME
         - [x] CUDA (real space)
         - [x] OpenACC
   - Partial Charge
      - [x] Non-EWALD
         - [x] CUDA
         - [x] OpenACC

         :warning: The NEUTRAL-GROUPS and NEIGHBOR-GROUPS keywords and associated code using
         the "jion" and "kion" arrays are not implemented. These mechanisms have been used
         in the past (esp. NEUTRAL-GROUPS) for OPLS force fields, but should not be necessary
         for calculations that use Ewald or that avoid electrostatic "cutoffs"

      - [x] PME
         - [x] CUDA (real space)
         - [x] OpenACC
   - PME Put Multipoles on Grid
      - [x] CUDA
      - [x] OpenACC
   - PME Convolution
      - [x] OpenACC
   - PME Compute Potential from Grid
      - [x] CUDA
      - [x] OpenACC
   - Non-PBC PME
      - [x] OpenACC

   :warning: Only `TINFOIL` PME boundary condition is available. `VACUUM` has not been implemented.
