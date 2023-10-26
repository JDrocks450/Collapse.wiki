**Programming Reference Materials**
In this article you can learn about the game actually works. 

# Level Generation
Learn all about how to make a level in Collapse!

## Level Generation Rulesets
`internal struct Collapse.Provider.GenerationRuleset`

![image](https://github.com/JDrocks450/Collapse/assets/16988651/ee1942d4-14c8-4437-8382-ac45b74b47ca)

**Generation rulesets expose the following values to tweak the gameplay experience:**
1. **Jellyfish**, **Anchors**, and **Bubbles **Enabled
2. How many rows there are on the board to start off
3. `Green`, `Blue`, `Yellow`, and `Purple` blocks being enabled/disabled for spawning in
4. `Green`, `Blue`, `Yellow`, and `Purple` bubbles being enabled/disabled for spawning in
5. How fast new blocks spawn in (Each tick is this much time elapsed from the last)
6. How many lines are needed to spawn in to complete the board. 

## Using the BoardProvider
`internal class BoardProvider : IProvider` 
_See: BoardProvider.cs_

> `GlacierEngine` exposes _Providers_ which will handle aspects of the game's mechanics so it can remain organized. 
_It is highly recommended to use the `BoardProvider` as opposed to directly accessing the `LevelGenerator`; however, it is at your discretion._ 

### Adding Levels to the BoardProvider
![image](https://github.com/JDrocks450/Collapse/assets/16988651/90ebb236-35f2-4ff3-8e6c-be224d1ef6f6)

You can define your own `GenerationRuleset` per level by editing the `rulesets` Dictionary in the `BoardProvider`

-----

`public GameBoard Generate(int Level)` _in: BoardProvider.cs_

This will use the `rulesets` Dictionary to load the level by the defined `GenerationRuleset` for the provided `Level` number. 

## Invoking the LevelGenerator Directly
`internal bool GenerateNew(GenerationRuleset ruleset, out GameBoard board)`
_See: LevelGeneration.cs_

Attempts to generate a new `GameBoard` using the given `GenerationRuleset` data.

## Using New Levels
`internal class GameplayScreen : GameObject` _See: GameplayScreen_

![image](https://github.com/JDrocks450/Collapse/assets/16988651/30cc7c92-1d2e-49f7-9167-41ee7e876f48)

The `GameplayScreen` hosts the Gameplay for Collapse. 

As you can see above, the `StartGame` function will clean-up the previous session and load the new level. 
_If your levels require custom logic to be loaded, you should do so in this function._

Since `GameBoard` inherits `GameObject` it can be added to the `GlacierEngine` object graph using the `GameObjectManager` referenced in the above example. 