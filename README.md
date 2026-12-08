# SeaShooter

A submarine-themed 2D arcade game in Java, inspired by Space Invaders.

## Overview

SeaShooter is a desktop game written in Java with AWT and Swing. You pilot a submarine and fire torpedoes at waves of squids and sharks, and each wave brings more and faster enemies.

## Features

- Keyboard controls for moving the submarine and firing torpedoes
- Two enemy types, Squid and Shark, with different movement
- Waves that raise the enemy count and speed
- Polygon-based collision detection between projectiles and enemies
- Double-buffered rendering for smooth animation
- Win and loss conditions with a status display

## Tech Stack

- **Language:** Java
- **Framework:** Java AWT and Swing
- **Tools:** Eclipse project files

## Architecture

Everything is in the `game` package under `src/`. `SeaShooter` holds the main method and window, `Game` runs the loop, `Submarine`, `Squid`, `Shark` and `Projectile` are the actors, `Enemy` and the `Damageable` interface share behavior, and `Polygon`, `Point` and `GameStatus` support collisions and state.

## Getting Started

### Prerequisites

- A JDK

### Installation

```sh
git clone https://github.com/aprameyak/SeaShooter.git
cd SeaShooter
mkdir -p out
javac -d out src/game/*.java
```

### Usage

```sh
java -cp out game.SeaShooter
```

The repository is also an Eclipse project (`.project`, `.classpath`).

## License

MIT. See [LICENSE](LICENSE).
