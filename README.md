# SeaShooter

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white&style=for-the-badge)

## About

**SeaShooter** is a submarine-themed 2D arcade game inspired by Space Invaders. Built entirely in **Java** using AWT and Swing, players pilot a submarine and fire torpedoes at descending waves of squids and sharks, with enemy speed and count ramping up each wave.

## Features

- Responsive keyboard controls for submarine movement and torpedo firing
- Two enemy types — Squid and Shark — with distinct movement patterns
- Wave-based progression that increases enemy count and speed over time
- Polygon-based collision detection between projectiles and enemies
- Double-buffered rendering via a custom Canvas class for smooth, flicker-free animation
- Game state tracking with win/loss conditions and status display
- Object-oriented architecture with reusable `Damageable` interface across enemy types

## Technology Stack

- **Language**: Java
- **Graphics**: Java AWT, Swing
