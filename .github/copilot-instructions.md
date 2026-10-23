# GitHub Copilot Instructions for RimWorld Mod "Choose Biome Commonality"

## Mod Overview and Purpose
The "Choose Biome Commonality" mod for RimWorld allows players to customize the commonality of each biome during world generation. This flexibility lets players adjust how frequently different biomes appear, enhancing their gameplay experience by providing a tailored world setup.

This mod supports both vanilla and modded biomes, ensuring broad compatibility with various game setups. It helps players create worlds that align with their preferences or story requirements, such as more deserts for an arid survival challenge or fewer tundras for a warmer game environment.

## Key Features and Systems
- **Biome Commonality Customization**: Offers players the ability to adjust the frequency at which each biome appears during the world generation phase of RimWorld.
- **Universal Compatibility**: Works seamlessly across all biomes, including those added by other mods.
- **User Settings**: Provides a settings interface where players can manage biome commonality preferences.

## Coding Patterns and Conventions
- **Code Structure**: The project is organized into specific C# files, each handling distinct aspects of the mod’s functionality.
- **Type and Member Naming**: Classes and methods use clear, descriptive naming conventions to improve code readability. For instance, `BiomeWorker_GetScore` and `ChooseBiomeCommonality_Mod`.
- **Main Entry Points**: The `Main` class serves as the entry point for linking the mod's functionality with RimWorld's game loop.

## XML Integration
- Currently, this mod does not utilize any XML files. All settings and data handling are managed through C# code. However, if future updates require XML definitions, they should adhere to RimWorld's XML file conventions, with explicit element and attribute usage where needed.

## Harmony Patching
- **Brrainz Harmony**: The mod depends on the Harmony library for altering game functionalities. This is a popular method in the RimWorld modding community to modify game mechanics without directly altering the base game code.
- **Patches**: Specifically, postfix patches are used for methods such as `BiomeWorker_GetScore` to inject custom logic or adjust behaviors post-execution, ensuring vanilla operations are altered minimally and reliably.

## Suggestions for Copilot
- **Pattern Recognition**: Recognize and suggest extensions to existing coding patterns, such as the structure of patches or player settings interfaces.
- **Code Comments**: Generate descriptive comments for complex logic, especially within Harmony patches, to aid future maintainability.
- **Expansion Preparation**: Suggest boilerplate code and patterns for potential expansions, like XML file integration if new settings need to be serialized.
- **Efficiency Improvements**: Propose optimizations in the existing code, focusing on performance improvements, particularly with regard to how commonality values are processed and applied during world generation.

This detailed instruction file should guide developers and contributors in understanding and expanding the "Choose Biome Commonality" mod while using GitHub Copilot to enhance productivity and maintain code quality.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

