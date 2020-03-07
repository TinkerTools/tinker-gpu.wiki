# Progress Labels
   - :heavy_check_mark: Completed
   - :speech_balloon: In Progress
   - :pause_button: On Hold
   - :white_large_square: Not Started
   - :bulb: Note
   - :warning: Warning

# Potential Energy Terms
**Van der Waals**
   - [ ] Lennard-Jones 12-6 :speech_balloon:
   - [x] Halgren Buffered 14-7

:bulb:
   - VDW 1-4 interactions for LJ potential is used in CHARMM. :speech_balloon:
   - The hydrogen reduction mechanism is only used in Halgren Buffered 14-7 potential.

**Electrostatics**
   - Permanent Quadrupole 
      - [x] Non-EWALD
      - [x] PME
   - AMOEBA Polarization (Thole)
      - [x] Non-EWALD
      - [x] PME
   - Partial Charge
      - [ ] Non-EWALD :speech_balloon:
      - [ ] PME :speech_balloon:

# Simulation Algorithms
**Thermostats**
   - [x] Bussi

**Barostats**
   - [ ] Monte Carlo :pause_button:

        |             | Isotropic | Anisotropic |
        |-------------|-----------|-------------|
        | Molecular   | :heavy_check_mark:   | :white_large_square: |
        | Atomic      | :white_large_square: | :white_large_square: |
        | Rigid Body  | :white_large_square: | :white_large_square: |

        :bulb: Coordinates will be scaled when box size changes in the Monte Carlo trial move.
        In Tinker, velocities are also scaled as the box size changes. We don't scale velocities here.

**Integrators**
   - [x] Verlet
   - [x] RESPA

   | Integrators | Thermostats | Barostats   |
   |-------------|-------------|-------------|
   | Verlet      | Bussi       | Monte Carlo |
   | RESPA       | Bussi       | Monte Carlo |

# Output
**Save Trajectory Frames and Restart Information in MD**
   - Similar to Tinker, we also named the function that repeatedly sends data from GPU to CPU `mdsave`.
   - Because we don't want to halt the GPU in the simulation while data being transferred to CPU, we decided
   to:
      - duplicate data on GPU, assuming copying data on GPU is significantly faster than
      transferring them to CPU;
      - create another CPU thread (the saving thread) only to write data to disk;
      - halt the simulation on GPU until duplication completes instead of transfer,
      then notify the saving thread;
      - the saving thread calls Tinker `mdsave` subroutine to write files;
      - ensure next duplication won't start until the current duplication finishes;
      - synchronize two CPU threads (major and saving) at the end of simulation.

   :bulb: Tinker uses files with extension `.dyn` to save the restart information, which doesn't require
   accelerations (only positions and velocities) in general. We are complying with it here, although Tinker
   also writes out accelerations for various reasons. As we are calling Tinker `mdsave` here,
   **acceleration values written to dyn files are actually random values and we will ignore them.
   Never feed them to Tinker** :warning:
