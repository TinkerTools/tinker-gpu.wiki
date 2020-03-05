# Progress Labels
   - :heavy_check_mark: Completed
   - :speech_balloon: In Progress
   - :pause_button: On Hold
   - :white_large_square: Not Started
   - :bulb: Note

# Potential Energy Terms
**Van der Waals**
   - [ ] Lennard-Jones 12-6 :speech_balloon:
   - [x] Halgren Buffered 14-7
   - [ ] VDW 1-4 interactions of all of the VDW potentials above :speech_balloon:

   :bulb: The hydrogen reduction mechanism is only used in Halgren Buffered 14-7 potential.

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