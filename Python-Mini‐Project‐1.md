<img src="https://github.com/Sciederrick/python-edu/blob/main/rock-paper-scissors-mini-project.webp" width="100%" style="object-fit: cover;"/>

# Rock-Paper-Scissors

```Python
import random
# Rock
# -- a rock crushes scissors
# Paper
# -- a paper can fold a rock
# Scissors
# -- cut's paper

# Scope: Simple terminal based application
# Tools: Python, Tkinter if GUI

# 1. Diplay a list of options (rock, paper, scissors)
welcome = """
	Welcome to the Rock, Paper, Scissors Game!
    """
print(welcome)
# 2. We have to take user input:
# Options:
# - `sys`
# - input()

user_input = input("Choose among rock, paper, scissors: ")
# 3. Declare a list with possible game options
game_options = ["rock", "paper", "scissors"]  

# 4. We generate random numbers between 1 and 3
computer_option = random.choice(game_options)

# 5.1 If the user input is equal to the "random pick" then its a draw
if user_input == computer_option:
	print("Draw")
# 5.2 user: "rock" computer: "paper" => "Lose"
elif user_input == "rock" and computer_option == "paper":
	print("You Lose! Try again.")    
# computer: "rock" => "Draw"
# computer: "scissors" => "Win"
elif user_input == "rock" and computer_option == "scissors":
	print("Congratulations. You Win!")
# 5.3 user: "scissors" computer: "paper" => "Win"
elif user_input == "scissors" and computer_option == "paper":
    print("Congratulations. You Win!")
#                     # computer: "scissors" => "Draw"
# computer: "rock" => "Lose"
elif user_input == "scissors" and computer_option == "rock":
    print("You Lose! Try Again.")
# 5.4 user: "paper" computer: "rock" => "Win"
elif user_input == "paper" and computer_option == "rock":
    print("Congratulations. You Win!")
# computer: "paper" => "Draw"
# computer: "scissors" => "Lose"
elif user_input == "paper" and computer_option == "scissors":
    print("You Lose! Try Again.")
    
# Product Evolution
# The game will include scores in future versions
# Ensure the game continues without exiting
# Calculate total score (wins, loses, draws). Include prizes.
# User input validation and Error Control
# Footnotes: Possible outputs:
# - Draw
# - Win
# - Lose
```