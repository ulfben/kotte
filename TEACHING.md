# Kotte — teaching scalable game worlds in C++

Kotte is a small game engine I developed for [Scalable Game Worlds in C++](https://www.uu.se/en/study/course?query=5SD820), a 7.5-credit course in the second year of our Game Programming minor at the [Department of Game Design, Uppsala University](https://www.uu.se/en/department/game-design), Campus Gotland. Built with C++26 and [raylib](https://www.raylib.com/), it provides the foundation for students’ own games and for the content pipelines they develop in the following course.

In their first year, students begin by programming games like Pong, Breakout and a space shooter. They apply what they have learned in Game Production 1 – Arcade Games, their first major game project. Here they explore unconventional input devices and games as a carnivalesque experience, entertaining both the player and the audience waiting in line.

In their second year, the programming challenges change. A single player-controlled entity, an infinitely scrolling world and successive waves of enemies are familiar territory. Now students need to learn how to handle games with **complex state**, potentially a great deal of it. Thousands of objects may coexist, move, interact and maintain relationships with one another. How do we represent that state, query it efficiently, and keep it consistent as objects appear and disappear?

That is the purpose of Scalable Game Worlds. Students work with a single, evolving codebase throughout the course, using observable problems and measurements to motivate architectural changes.

![Lecture illustration of three bombs triggering a chain reaction](assets/teaching/01-chain-reaction.gif)

*From the introductory lecture. A chain reaction illustrates how one gameplay event can trigger further events and why their order and the lifetime of the participating entities matter. Students can explore this mechanic as one of the final-project extensions.*

## From a tile map to a game architecture

The first six weeks take Kotte from a small tile-based game to an engine capable of exploring a world of thousands of entities with movement, collisions, bomb placement and destruction.

| Stage | Architectural focus |
| --- | --- |
| [1. Foundations](https://github.com/ulfben/kotte/tree/2026-week-01) | World representation, coordinate spaces, update and rendering boundaries, diagnostics. |
| [2. Camera and tile culling](https://github.com/ulfben/kotte/tree/2026-week-02) | World-to-screen transformations and selecting visible tiles directly from a larger map. |
| [3. Entities and rendering](https://github.com/ulfben/kotte/tree/2026-week-03) | Entity storage, visibility, extracting frame-local render commands and sorting them by layer and depth. |
| [4. Spatial partitioning](https://github.com/ulfben/kotte/tree/2026-week-04) | A uniform spatial grid that narrows queries to nearby candidates, with exact tests to establish the result. |
| [5. Collision](https://github.com/ulfben/kotte/tree/2026-week-05) | Reusing the spatial index for collision detection, handling contact and keeping the index in sync as objects move. |
| [6. Identity and lifetime](https://github.com/ulfben/kotte/tree/2026-week-06-reference) | Generational handles, relationships between entities, gameplay events, and deferred creation and destruction. |

![A Week 3 Kotte world with on-screen rendering diagnostics](assets/kotte-week03.png)

*Week 3. In this view of a world with 24,000 tiles and 5,756 entities, the game produces just 158 entity render commands. The next stage tackles the cost of examining every entity to find those that are visible. Students compare the query counts at the same camera position and check that the resulting visible set is identical.*

![Lecture illustration of a bomb using a local spatial query](assets/teaching/06-bomb-local-culling.gif)

*From the introductory lecture. Even in a large world, a bomb explosion only needs to query nearby spatial cells and test their candidates against the blast.*

Throughout the course, students work with ownership and resource lifetime, value types, standard library algorithms, data locality and the trade-offs involved in selecting data structures. The engine is deliberately small enough for students to follow how these choices affect a running game.

## Final project

During the remaining four weeks, each student turns the shared [Week 6 reference implementation](https://github.com/ulfben/kotte/tree/2026-week-06-reference) into a complete Bomberman-style game. The core requirements include player damage and death, round states and an objective, safe restart, solid bombs that their owner can escape, and a collectible power-up. Students choose three further gameplay extensions.

The project is assessed through the implementation, documented checks of gameplay and its edge cases, and an individual demonstration and discussion of the code. For Pass with Distinction, students also investigate an engineering decision in their own implementation and support their conclusion with evidence.

## From engine programming to game production

Scalable Game Worlds is followed by [Data Driven Graphics and Game Programming](https://www.uu.se/en/study/course?query=5SD821) in the same semester of the [programme](https://www.uu.se/en/study/outline?query=657ab63e-664a-4960-ada7-dcc8032c2a65). Building on Kotte's core architecture, students develop the systems and asset pipelines that allow game programmers to work effectively with designers, artists and the other disciplines involved in a game project.

That means loading and managing textures, sprite sheets and audio, supporting authored level layouts and game configuration, serialising and deserialising game data, and hot-reloading assets to shorten iteration times. Configurable input, procedural content generation and integration with external tools are also part of the course.

Together, the two courses connect the engineering of a game engine with the practical needs of multidisciplinary game production. Students learn how to build a game that can grow in complexity and how to make that game a platform on which a development team can create and iterate on content.

The lecture animations use [Bombman 2D Resources](https://opengameart.org/content/bombman-2d-resources) by drummyfish (CC0, [asset licence](assets/raw/bombman/LICENSE.txt)).

[Scalable Game Worlds syllabus](https://www.uu.se/en/study/syllabus?query=6751b031-a906-11f0-b7df-f9101f074b4e) · [Data Driven Graphics and Game Programming syllabus](https://www.uu.se/en/study/syllabus?query=0d7a07e3-aa97-11f0-b7df-f9101f074b4e)
