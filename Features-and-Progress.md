# Potential Energy Terms
**Van der Waals**
   - [ ] Lennard-Jones 12-6
   - [x] Halgren Buffered 14-7

# Simulation Algorithms
**Thermostats**
   - [x] Bussi

**Barostats**
   - [ ] Monte Carlo

        |             | Isotropic | Anisotropic |
        |-------------|-----------|-------------|
        | Molecular   | <ul><li> [x] </li></ul> | <ul><li> [ ] </li></ul> |
        | Atomic      | <ul><li> [ ] </li></ul> | <ul><li> [ ] </li></ul> |
        | Rigid Body  | <ul><li> [ ] </li></ul> | <ul><li> [ ] </li></ul> |

        Coordinates will be scaled when box size changes in the Monte Carlo trial move.
        In Tinker, velocities are also scaled as the box size changes. We don't scale velocities here.

**Integrators**
   - [x] Verlet
   - [x] RESPA

| Integrators | Thermostats | Barostats   |
|-------------|-------------|-------------|
| Verlet      | Bussi       | Monte Carlo |
| RESPA       | Bussi       |             |