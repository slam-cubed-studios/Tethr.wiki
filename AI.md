# Overview

The AI entities in the game will act as _**obstacles**_ and _**threats**_ to the player. Their primary goal will be to _**slow the player down**_ rather than kill them. Additionally, they will provide variety to the gameplay by applying pressure at specific points unlike other inanimate entities, such as static and dynamic obstacles, which maintain a more rigid and predictable nature.

***


# Architecture

The AI will be implemented using [**Unity Behavior**](https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/index.html) (Behaviour Trees). Each AI entity will operate using custom _**Actions**_ grouped together to exhibit certain behaviours e.g. (Idling, Patrolling, Chasing etc.). These grouped _**Actions**_ will be handled using various _**Conditions**_ that dictate what should happen based on a combination of external/internal factors.

<p align="center"><img width="602" height="347" alt="UnityBehaviourTreeExample" src="https://github.com/user-attachments/assets/14e6b03c-8603-4a58-bc15-b81f798c208b" /></p>

***


# Behaviours

A list of the behaviours that the AI could/will perform as a result of combined actions:
* **Idle** - The AI remains stationary for a random duration.
* **Patrol** - The AI moves around the environment in a specific way.
* **Chase** - The AI chases the player when they detect them.
* **Attack** - The AI attacks the player when the player is close enough.
* **TakeDamage** - The AI gets damaged by an external factor (Optional).
* **Dead** - The AI dies when its health goes to 0.

***


# Shared/Unique Components

The player and AIs are both characters, so it makes sense that they may share some common data/functionalities. To maintain the Single Responsibility Principle and ensure modularity & extendability, relating data & functionality will be integrated into components. This approach also prevents the creation of a god class holding different types of data together.


## Health Component

Responsible for tracking and modifying health values e.g. (Storing MaxHealth & CurrentHealth, Handle Taking Damage, Triggering Death Behaviour, Invincibility Behaviour, Health Related Events).


## Detection Component

Responsible for detecting the chosen target e.g. (Distance-Based Detection, FOV-Based Detection, Trigger Volume-Based [Box] Detection, Detection Range Debug Visualisation, Detection Related Events).


## AI Movement Component

Responsible for AI movement e.g. (Speed, Movement Type [Walking, Flying], Movement Method [Point Based, Following Target, Bounds/Ledge-Detection Based], Path Debug Visualisation, Movement Related Events). Derives common data/functionality from a base movement component?


## Combat Component

Responsible for attacking e.g. (Damage, Attack Range, Attack Cooldown, Attack Range Debug Visualisation, Combat Related Events).

***


# Archetypes

This section explains the different types of enemies within the game.


## Walking Enemies

Ground-based entities that move along the floor. They are a standard enemy that will attempt to engage the player whenever the player enters their domain. Their objective is similar to those of static/dynamic obstacles, which aim to put consistent pressure on the player throughout the level. 


### Typical Behaviour

* **Idle** for randomised periods of time.
* **Patrol** their designated areas using their chosen methods (Point-to-point or Bounds/Ledge Based).
* **Chase** their target when they detect them.
* **Attack** their target when they get close enough to them.
* **Take Damage** when they are hit.
* **Die** when their health drops to 0.


### Notes

Walking enemies will likely be _**one-hit-kill**_ enemies to maintain their obstacle-like role, intended to slow the player down rather than completely halt them in their tracks.


## Flying Enemies

Air-based entities that move through the air, disregarding any collisions in the world other than with their target. They are a unique enemy that will continuously chase the player until destroyed by the player. Their objective is similar to walking enemies in that they put consistent pressure on the player throughout the level, but they do so from all angles.


### Typical Behaviour

* **Chase** their target continuously.
* **Attack** their target when they get close enough to them.
* **Take Damage* when they are hit.
* **Die** when their health drops to 0.


### Notes

Flying enemies will likely be _**one-hit-kill**_ enemies to maintain their obstacle-like role, intended to slow the player down rather than completely halt them in their tracks. The difference between them and walking enemies will be that if they do attack their target, they will automatically die as they are intended to be more of a missile-like enemy as opposed to a living one, however the implementation will allow for both types.

***


# Systems


## AI Spawner (Optional)

System that handles spawning of AIs in designated areas provided by the developer. Designated areas are visible and adjustable by the developer via the editor and can feature completely unique configurations. Each designated area can have a max AI cap, as well as a list of AI types to randomly choose from, where each AI’s chance of getting chosen can be adjusted. AI configurations will use ScriptableObjects to serve as a centralised way to adjust their values and allow for easier interchangeability with other configurations when needed. This will provide unique gameplay within every level playthrough without the need for more complex features like procedural generation to achieve a similar effect.

<p align="center"><img width="770" height="408" alt="AISpawnerExample" src="https://github.com/user-attachments/assets/63a3f5a3-7927-473d-860f-ee177588fefe" /></p>

***


# Editor Tools/Utilities

Aimed to help developers when it comes to configuring or placing AI in the level editor.


## Ground Alignment Tool

Automatically adjusts the grounded enemy’s height so it sits correctly on the floor. Since grounded enemies don’t have rigid bodies, they need some way to auto align themselves with the floor to appear as if they are standing on it. This prevents the need for developers to have to manually align enemies with the floor, ensuring consistent floor alignment across the board as well as quicker level design.

This feature could either be implemented as a tool that automatically runs in the editor or as a utility that automatically runs at the beginning of each level. 

<p align="center"><img width="311" height="443" alt="GroundAlignmentToolExample" src="https://github.com/user-attachments/assets/0d96139b-a001-4a69-ad34-01e996969c7c" /></p>


## Patrol Path Tool

The point-to-point movement method will allow you to choose any number of points you want the AI to patrol. These will be clearly visualised in the editor to aid in point placement. Additionally, this path tool can also be implemented for other movement methods like follow target.


### Optional Features

* Ability to choose the way in which the points are traversed (Start to Finish and Repeat, Ping-Pong [Back and Forth] etc.).
* Ability to exclude/include certain axes e.g. (Ground enemies would only take into account the x-axis values of traversal points, but for other types this could be changed to include both X & Y values etc.).

<p align="center"><img width="602" height="297" alt="PatrolPathToolExample" src="https://github.com/user-attachments/assets/e790f5dc-e905-4d62-9dd4-ab3e548b7a2d" /></p>

***


# Debugging Tools

Tools provided to help developers understand what the AI is doing during gameplay.


## State Display

Enum value displayed in the inspector, representing the specific behaviour that an AI is currently performing within its behaviour tree to aid further in the debugging of an AIs current behaviour.


## Visualisers

* Visual Debugging for [**Detection Values**](https://github.com/slam-cubed-studios/Tethr/wiki/AI#detection-component)
* Visual Debugging for [**Movement Paths**](https://github.com/slam-cubed-studios/Tethr/wiki/AI#ai-movement-component)
* Visual Debugging for [**Combat Values**](https://github.com/slam-cubed-studios/Tethr/wiki/AI#combat-component)
* Visual Debugging for [**AI Spawner Areas**](https://github.com/slam-cubed-studios/Tethr/wiki/AI#ai-spawner-optional)
* Visual Debugging for [**Ground Alignment**](https://github.com/slam-cubed-studios/Tethr/wiki/AI#ground-alignment-tool)

***


# Future Improvements

Add 2D pathfinding to make the AIs more responsive and complex providing for a much more intense player experience. A good article that describes a high-level overview of how this could be achieved can be found [**here**](https://diesoft.games/2024/08/18/devlog-pathfinding.html).
