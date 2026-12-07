# CSC425-TicTacThink-Course-Project

## Team Member Information

**Sydney Boomer** - Implement the original Minimax algorithm and develop test cases to evaluate the AI. Contribute to project reports and presentation.

**Cade Lederer** - Develop the game board, legal moves, turn management, and win/draw detection. Implement Alpha-Beta Pruning and contribute to simulations, project reports, and presentation.

Both members are involved with the overall development of the game application, testing, and documentation of results.

## Description of Project

The purpose of this project is to create an AI that challenges the player to a game of Tic-Tac-Toe. The Minimax search method is implemented so that the AI makes the best move depending on the state of the game. This project examines how search algorithms decide to make the best choice based on several possible situations.

The game is defined as a two-player, turn-based, zero-sum game. The AI acts as the maximizing player, while the human player acts as the minimizing player. The algorithm evaluates possible future game states to determine the best move.

After implementing the original Minimax algorithm, we expanded the project to include Alpha-Beta Pruning. This enhancement allows the AI to skip searching branches of the game tree that will not affect the final decision. The goal was to improve runtime performance while maintaining the same decisions as the original Minimax algorithm.

## How the AI Approach Works

The AI uses adversarial search to evaluate possible moves and their outcomes.

- **Minimax:** Uses recursion to explore possible game states and determine the best move. The AI seeks the maximum score, while the opponent is assumed to seek the minimum score.
- **Utility Function:** Assigns scores to terminal game states. An AI win receives a score of 10 minus the search depth, an opponent win receives a score of the search depth minus 10, and a draw receives a score of 0. This encourages the AI to win sooner and delay a loss when one cannot be avoided.
- **Alpha-Beta Pruning:** Improves the Minimax search by eliminating branches that cannot produce a better decision. It reduces unnecessary searching while preserving the result of the original Minimax decision.

## Dataset / Resources

This project does not use an external dataset or a machine-learning training process. Instead, the problem environment is the set of legal Tic-Tac-Toe board configurations that can be reached by taking turns and placing X and O marks. The AI evaluates these states during search.

The board is represented internally as a list containing nine positions. Each position is either available or occupied by one of the two players' marks.

**Development Environment:**
- Python
- Google Colab

**References:**

GeeksforGeeks. Minimax Algorithm in Game Theory.  
https://www.geeksforgeeks.org/dsa/minimax-algorithm-in-game-theory-set-1-introduction/  
A reference for understanding and implementing Minimax.

Python Software Foundation. Python 3 Documentation.  
https://docs.python.org/3/  
Official documentation for the Python features used in the application.

Real Python. Recursion in Python.  
https://realpython.com/python-recursion/  
An explanation of recursion, which Minimax uses to explore possible game states.

Russell, Stuart, and Norvig, Peter. (2021). Artificial Intelligence: A Modern Approach, Fourth Edition. Pearson.

PCMag. Why Teaching AI to Play Games Is Important.  
https://www.pcmag.com/opinions/why-teaching-ai-to-play-games-is-important  
A reference for understanding why games are studied in AI and how they relate to bigger ideas.

GeeksforGeeks. Alpha-Beta Pruning in Adversarial Search Algorithms.  
https://www.geeksforgeeks.org/artificial-intelligence/alpha-beta-pruning-in-adversarial-search-algorithms/  
Further understanding of the Alpha-Beta Pruning technique.

## Installation and How to Run

The project was developed and tested using Google Colab and Python.

1. Open the project notebook in Google Colab.
2. Make sure all notebook cells are available.
3. Run the notebook cells in order to execute the application.
4. Follow the game prompts to play Tic-Tac-Toe against the AI.

Google Colab provides the Python environment needed to run the project, so a separate local Python installation is not required when using Colab.

## Main Results

The AI was tested using selected game situations and simulated games to evaluate its decision-making.

**Game Situation Testing**

The AI was tested in several situations to confirm that it could:
- Take an available winning move.
- Block the opponent's winning move.
- Recognize and respond to a fork situation.

These examples demonstrate that the AI's behavior changes depending on the current board configuration and winning opportunities available for either player.

**Simulated Games**

A total of 2,000 games were simulated for each algorithm: 1,000 games with the user starting first and 1,000 games with the AI starting first. The opponent's move was selected randomly from the available unoccupied positions.

| Starting Player | Games Played | User Wins | AI Wins | Draws |
|---|---:|---:|---:|---:|
| User starts | 1,000 | 0 | 803 | 197 |
| AI starts | 1,000 | 0 | 998 | 2 |

Both Minimax and Alpha-Beta Pruning produced the exact same simulation results. The AI won or drew every game and did not lose to the random opponent.

**Runtime Performance**

Alpha-Beta Pruning was also tested against the original Minimax algorithm using three game scenarios.

| Test | Minimax Runtime | Alpha-Beta Runtime |
|---|---:|---:|
| 1 | 0.80135 seconds | 0.13351 seconds |
| 2 | 7.78712 seconds | 0.50821 seconds |
| 3 | 9.69323 seconds | 0.51371 seconds |

Across all three tests, Alpha-Beta Pruning reduced both runtime and the number of nodes explored. Runtime reductions ranged from approximately 83.3% to 94.7%.

The most interesting finding was that Alpha-Beta Pruning produced the exact same decisions and simulation results as the original Minimax algorithm while substantially reducing the search work required.

## External Code, Models, Datasets, and AI Tools

- **External datasets:** None. The AI evaluates possible Tic-Tac-Toe board configurations rather than using an external dataset.
- **Pretrained models:** None. The project uses a search-based AI rather than a trained machine-learning model.
- **External code:** The project implements Minimax and Alpha-Beta Pruning for the Tic-Tac-Toe application. The references listed above were used for understanding the algorithms and related concepts.
- **Development tools:** Python and Google Colab were used to develop and test the application.
