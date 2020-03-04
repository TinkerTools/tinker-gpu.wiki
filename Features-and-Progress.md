# Potential Energy Terms
**Van der Waals**
   - [ ] Lennard-Jones 12-6
   - :heavy_check_mark: Halgren Buffered 14-7

# Simulation Algorithms
**Thermostats**
   - :heavy_check_mark: Bussi

**Barostats**
   - [ ] Monte Carlo

        |             | Isotropic | Anisotropic |
        |-------------|-----------|-------------|
        | Molecular   | :heavy_check_mark:      | <ul><li> [ ] </li></ul> |
        | Atomic      | <ul><li> [ ] </li></ul> | <ul><li> [ ] </li></ul> |
        | Rigid Body  | <ul><li> [ ] </li></ul> | <ul><li> [ ] </li></ul> |

        Coordinates will be scaled when box size changes in the Monte Carlo trial move.
        In Tinker, velocities are also scaled as the box size changes. We don't scale velocities here.

**Integrators**
   - :heavy_check_mark: Verlet
   - :heavy_check_mark: RESPA

| Integrators | Thermostats | Barostats   |
|-------------|-------------|-------------|
| Verlet      | Bussi       | Monte Carlo |
| RESPA       | Bussi       | Monte Carlo |