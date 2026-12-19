# Genetic Programming for Symbolic Regression

A genetic programming project that evolves mathematical expression trees to approximate target functions.

The goal is to find an expression whose outputs are close to the target function over a set of input values.

## How It Works

### Expression Representation

Each candidate solution is represented as a binary expression tree. Nodes can contain:

- Arithmetic operators: `+`, `-`, `*`, `/`
- Mathematical functions: `sin`, `cos`, `sqrt`, and exponentiation (`^`)
- Terminals: `x`, `e`, and `pi`
- Numeric constants

Each node has a depth, measured from the root.

### Initial Population

The initial population is generated from random expression trees with randomly selected depths between 2 and 5.

### Parent Selection

Parents are selected using a combination of fitness-based and random selection:

1. Select the best individual from the previous generation.
2. Select 20% of the population from the highest-performing individuals.
3. Select another 30% randomly.

### Crossover

A random crossover point is selected in each parent tree, and the corresponding subtrees are exchanged to produce offspring.

### Population Replacement

The next generation is formed by:

1. Keeping the best individual from the previous generation.
2. Carrying over 20% of the best individuals.
3. Adding 30% randomly selected individuals.
4. Replacing the remaining 50% with offspring.

### Stopping Condition

Evolution stops after the configured number of generations.

## Experiments

The algorithm was tested against three polynomial functions, with three runs for each target.

### Target 1

`f(x) = x² + 2x + 1`

| Run | Best expression | MSE | Accuracy |
|---|---|---:|---:|
| 1 | Not recorded | 118.5451 | 0.8883 |
| 2 | `x * (x + 2)` | 101.0000 | 0.9048 |
| 3 | `x + (x * x)` | 135.0067 | 0.8727 |

### Target 2

`f(x) = x³ + 2x² + 3x + 1`

| Run | Best expression | MSE | Accuracy |
|---|---|---:|---:|
| 1 | `((x * x) + x) * ((x + pi) - 0)` | 357.0269 | 0.9979 |
| 2 | `(x * x) + ((pi * x) + (((x * 8) + x) * x))` | 301.6818 | 0.9982 |
| 3 | `x + ((9 - x) + ((2 + x) * (x * pi)))` | 255.0067 | 0.9985 |

### Target 3

`f(x) = x⁴ + 2x³ + 3x² + 4x + 1`

| Run | Best expression | MSE | Accuracy |
|---|---|---:|---:|
| 1 | `((e ^ 0) + (1 + x)) + (cos(1) + (5 + ((0 + x) + ((9 * x) + (((1 + 1) + (10 * x)) + pi))))))` | 62973.9813 | 0.9929 |
| 2 | `((9 + 6) * (pi + pi)) + ((e + x) + (((2 + x) * x) * pi))` | 9086.7123 | 0.9990 |
| 3 | `(sqrt(7) + (8 * 9)) + (cos(0) * (((x * x) + (x * 2)) * ((x * x) - cos((sqrt(2) + x))))))` | 9955.0791 | 0.9989 |

*Note: Accuracy values and MSE are reproduced from the original project report; the accuracy formula is not specified here.*

## A Debugging Lesson: Shallow vs. Deep Copy

One of the most important issues encountered during development was an unexpected increase in MSE, even when the best individual was supposed to remain unchanged between generations.

The cause was **shallow copying**: multiple parts of the population could reference the same tree nodes. Mutating one individual could therefore unintentionally affect another.

Switching to deep copies ensured that individuals had independent expression trees and fixed the unintended mutation issue.

## Takeaway

This project explores how genetic programming can discover mathematical expressions through selection, crossover, and evolutionary search. The experiments also highlight practical implementation details—especially safe tree copying and mutation isolation—that can strongly affect evolutionary algorithms.
