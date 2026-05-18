RPG Character Builder

A Python program that creates a role-playing game (RPG) character by validating the character name and stat points, then displaying a formatted character sheet.

Features:
Validates character names:
Must be a string
Cannot be empty
Maximum 10 characters
No spaces allowed
Validates character stats:
Must be integers
Each stat must be between 1 and 4
Total stat points must equal 7
Generates visual stat bars using filled (●) and empty (○) dots

Stats:
STR – Strength
INT – Intelligence
CHA – Charisma

Example Output:
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○

Example Usage:
print(create_character('ren', 4, 2, 1))
Concepts Used

Functions:
Input validation
Conditional statements
String multiplication
String concatenation
Formatted output
How to Run
python rpg_character_builder.py
