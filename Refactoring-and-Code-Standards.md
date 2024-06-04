# Refactoring and Code Standards

## Introduction
Maintaining consistent coding standards and practices is essential for code readability, maintainability, and collaboration. In our project, we follow specific conventions to ensure high-quality code. Let's dive into the details:

## Naming Conventions
1. **Snake Case**: We use snake case for variable and function names. Snake case separates words with underscores (e.g., `user_id`, `player_health`).
2. **Type Annotations**: Always add type annotations to variables and function parameters. This helps improve code clarity and enables static type checking.
3. **Return Types**: Specify the return type of all functions. For example:
   ```gdscript
   func calculate_damage(player_health: int, enemy_attack: int) -> int:
       # Calculate damage logic
       return damage
4. **Class Names**: Use class_name for all classes. This convention ensures consistency and readability.

## Refactoring examples
1. [Added datatypes and return types.](https://github.com/Mex777/BCC/commit/365af7ef60a5610957d150d96d782c0116fad5d5)
2. [Refactored Levels.](https://github.com/Mex777/BCC/commit/e559668ac057a5d9cad8fc4537a9cbeb079be673) -> Created an abstract level from which the levels inherit, for better reusability.
3. [Refactored Aurora.](https://github.com/Mex777/BCC/commit/73ac19098bf4c4a7d8cbcc54776b4b74c6c2e23f) -> Added feature for changing skin at runtime.
Added functionality for camera limits such that you don't have to make Aurora local on each scene.
Added the skin in the save file.
4. [Added comments and styled code.](https://github.com/Mex777/BCC/commit/48788e03d65a37017d1fda614e4bf60e566ced68)