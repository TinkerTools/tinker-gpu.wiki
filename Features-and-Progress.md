# Progress Labels
   - :heavy_check_mark: Completed
   - :speech_balloon: In Progress
   - :pause_button: On Hold
   - :white_large_square: Not Started
   - :bulb: Note
   - :warning: Warning

# Programs
   - analyze
      - [x] e flag
      - [x] v flag
   - dynamic
   - minimize :speech_balloon:
   - testgrad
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

   :warning: Non-PBC PME is not available yet.

   :warning: Only `TINFOIL` PME boundary condition is available. `VACUUM` has not been implemented.

**Valence Terms**
   - Bond Stretching

# Simulation Algorithms
**Thermostats**
   - [x] Bussi

   :bulb: Bussi thermostat needs a random variable, which is computed as the sum the squares of k N(0,1) random
   numbers. This is equivalent to chi-squared distribution with k degrees of freedom. We used the equivalent
   Gamma(k/2,1/2) (or Gamma(k/2,2) if the definition is different, both should include the `exp(-x/2)` term)
   distribution here.

**Barostats**
   - [ ] Monte Carlo :pause_button:

      |             | Isotropic | Anisotropic |
      |-------------|-----------|-------------|
      | Molecular   | :heavy_check_mark:   | :white_large_square: |
      | Atomic      | :white_large_square: | :white_large_square: |
      | Rigid Body  | :white_large_square: | :white_large_square: |

      :bulb: Coordinates will be scaled when box size changes in the Monte Carlo trial move.
      In Tinker, velocities are also scaled as the box size changes. We don't scale velocities here.

      :bulb: Tinker uses velocity-based kinetic energy but we are using an ideal gas kinetic energy.

**Integrators**
   - [x] Verlet
   - [x] RESPA

   | Integrators | Thermostats | Barostats   |
   |-------------|-------------|-------------|
   | Verlet      | Bussi       | Monte Carlo |
   | RESPA       | Bussi       | Monte Carlo |

# Outputs
**Save Trajectory Frames and Restart Information in MD**
   - Similar to Tinker, we also named the function that repeatedly sends data from GPU to CPU `mdsave`.
   - Because we don't want to halt the GPU in the simulation while data being transferred to CPU, we decided
   that:
      - to duplicate data on GPU, assuming copying data on GPU is significantly faster than
      transferring them to CPU;
      - to create another CPU thread (the saving thread) only to write data to disk;
      - to halt the simulation on GPU until duplication (instead of transfer) completes,
      then notify the saving thread;
      - when notified, the saving thread actively retrieves the duplicated GPU data to CPU,
      then calls Tinker `mdsave` subroutine to save data in files;
      - next duplication won't start until current duplication finishes;
      - synchronize two CPU threads (major and saving) at the end of simulation.

   :bulb: Tinker uses `.dyn` files to save the restart information, which doesn't require
   accelerations (only positions and velocities) in general. We comply with it, although Tinker
   writes out accelerations for various reasons. As we are calling Tinker `mdsave` here,
   **acceleration values written to .dyn files are actually random values and we will ignore them.
   Never feed them to Tinker** :warning:
