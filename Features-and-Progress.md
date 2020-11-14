# Progress Labels
   - :heavy_check_mark: Completed
   - :speech_balloon: In Progress
   - :pause_button: On Hold
   - :white_large_square: Not Started
   - :bulb: Note
   - :warning: Warning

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
