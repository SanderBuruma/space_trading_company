# Rocket Trading Company

This is a simple space trading game built with PyGame.

## Project Structure

- `main.py`: The main entry point of the game.
- `classes/`: This directory contains all the classes used in the game.
  - `entity.py`: The base class for all objects in the game.
  - `celestial_body.py`: A class for celestial bodies like planets and stars.
  - `planet.py`: A class for planets.
  - `star.py`: A class for stars.
  - `atmosphere.py`: A class for atmospheres.
  - `rocket.py`: A class for the player's rocket.
- `tests/`: This directory contains all the tests for the game.
  - `celestialbody.py`: Tests for the `CelestialBody` class.

## Classes

### Entity

The base class for all objects in the game.

- `x`: The x-coordinate of the entity.
- `y`: The y-coordinate of the entity.
- `velocity_x`: The velocity of the entity on the x-axis.
- `velocity_y`: The velocity of the entity on the y-axis.

### CelestialBody

A class for celestial bodies like planets and stars. Inherits from `Entity`.

- `mass`: The mass of the celestial body.
- `radius`: The radius of the celestial body.
- `surface_gravity`: The surface gravity of the celestial body.

### Planet

A class for planets. Inherits from `CelestialBody`.

- `atmosphere`: The atmosphere of the planet.

### Star

A class for stars. Inherits from `CelestialBody`.

### Atmosphere

A class for atmospheres.

- `density`: The density of the atmosphere.
- `scaling`: The scaling of the atmosphere.
- `color`: The color of the atmosphere.

### Rocket

A class for the player's rocket.

- `parent_body`: The parent body of the rocket.
- `fuel_mass`: The mass of the fuel in the rocket.
- `empty_mass`: The empty mass of the rocket.
- `exhaust_velocity`: The exhaust velocity of the rocket.
- `fuel_flow_rate`: The fuel flow rate of the rocket.
- `ballistic_coefficient`: The ballistic coefficient of the rocket.
- `next_stage`: The next stage of the rocket.
- `mass`: The total mass of the rocket.
- `dv`: The delta-v of the rocket.
- `thrust`: The thrust of the rocket.
- `acceleration`: The acceleration of the rocket.
- `thrust_to_weight_ratio`: The thrust-to-weight ratio of the rocket.

## How to run

1. Install PyGame: `pip install pygame`
2. Run the game: `python main.py`
