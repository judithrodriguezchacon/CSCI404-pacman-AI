# CSCI 404: Pac-Man AI

Coursework for CSCI 404 - Artificial Intelligence at the Colorado School of Mines, based on UC Berkeley's CS 188 Pac-Man projects.

## Projects

| Folder | Topics | 
| --- | --- | 
| [01-python-tutorial](01-python-tutorial) | Python basics | 
| [02-search](02-search) | DFS, BFS, uniform cost search, A* | 
| [03-multiagent](03-multiagent) | Reflex agent, minimax, alpha-beta pruning, expectimax | 
| [04-tracking](04-tracking) | Bayes nets, variable elimination, exact inference | 


Run the following inside 02-search to watch Pac-Man solve a maze!!

```bash
python3 pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
```
![Pac-Man solving mediumMaze with BFS](images/pacman-bfs.png)

## Credits

The Pac-Man AI projects were developed at [UC Berkeley](https://inst.eecs.berkeley.edu/~cs188/archive/fa24/projects/). The core projects and autograders were primarily created by John DeNero and Dan Klein. Student-side autograding was added by Brad Miller, Nick Hay, and Pieter Abbeel.
