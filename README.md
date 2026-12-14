# IC-4700 — Programming Languages

<p align="center">
  <img alt="Racket" src="https://img.shields.io/badge/Racket-9F1D20?style=plastic&logo=racket&logoColor=white">
  <img alt="Prolog" src="https://img.shields.io/badge/-Prolog-CA4245?style=plastic">
  <img alt="Erlang" src="https://img.shields.io/badge/Erlang-A90533?style=plastic&logo=erlang&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=plastic&logo=openjdk&logoColor=white">
  <img alt="C" src="https://img.shields.io/badge/C-555555?style=plastic&logo=c&logoColor=white">
  <a href="LICENSE"><img alt="License GPL-3.0" src="https://img.shields.io/github/license/tonys183/IC-4700-Lenguajes-Proyectos?style=plastic&label=License&logo=opensourceinitiative&logoColor=white"></a>
</p>

<p align="center">
  <a href="#project-i-genetic-programming">Project I</a> · <a href="#project-ii-mastermind">Project II</a> · <a href="#project-iii-horse-poker-engine">Project III</a>
</p>

Projects for the Programming Languages course (IC-4700), developed with Racket/Scheme, Prolog, Erlang, Java, and C. The projects explore different paradigms and the integration of languages to solve problems involving search, function generation, and games.

## Project I (Genetic programming)

The project consisted of generating a function of two variables that approximated a set of three-dimensional points. Using samples of the form $(x, y, z)$, the goal was to find an expression capable of producing values close to those observed, using genetic programming to successively improve a population of candidate functions.

To solve the problem, expressions were represented as trees in Racket/Scheme, and mechanisms for random generation, error evaluation, selection, elitism, crossover, and mutation were implemented. The evaluation accounts for operations that may produce invalid results, such as division by zero or logarithms outside their domain. A three-dimensional visualization was also added to compare the input points with the surface of the best function and observe the evolution of the search.

## Project II (Mastermind)

The project consisted of implementing the game Mastermind and a player capable of deducing a secret code from the clues obtained with each guess. The responses distinguish colors that match in position from those that appear in the code in a different position. The project aimed to combine functional and logic programming through two modules that could interact through the console.

The solution divides responsibilities between Erlang and Prolog. The Erlang module generates the secret code, receives guesses, and calculates clues, while the Prolog player keeps a record of guesses and searches for combinations consistent with previous responses. To narrow the possibilities, it uses constraints and eliminates colors and positions, relying on candidate generation and backtracking. The two programs interact by passing guesses and clues between their consoles.

## Project III (HORSE poker engine)

The project consisted of developing a poker engine for variants of the HORSE format, combining object-oriented programming in Java with structured programming in C. The proposed engine had to coordinate players, dealing, turns, betting, and pot distribution, as well as evaluate hands according to the rules of the game variant.

The implementation separates the graphical interface and game coordination in Java from hand analysis in C, connecting the components through sockets. The Java code organizes cards, players, tables, game commands, and pot management, while the C component evaluates card combinations. A graphical client was also developed with JavaFX to receive game updates and allow the user to interact with the table.
