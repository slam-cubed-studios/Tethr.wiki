Page housing design documents for the game's AI.


# Overview

The AI entities in the game will act as _**obstacles**_ and _**threats**_ to the player. Their primary goal will be to _**slow the player down**_ rather than kill them. Additionally, they will provide variety to the gameplay by applying pressure at specific points unlike other inanimate entities, such as static and dynamic obstacles, which maintain a more rigid and predictable nature.


# AI Architecture

The AI will be implemented using [**Unity Behavior**](https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/index.html) (Behaviour Trees). Each AI entity will operate using custom _**Actions**_ grouped together to exhibit certain behaviours e.g. (Idling, Patrolling, Chasing etc.). These grouped _**Actions**_ will be handled using various _**Conditions**_ that dictate what should happen based on a combination of external/internal factors.