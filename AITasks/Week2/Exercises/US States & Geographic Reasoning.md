# Logic Programming: US States & Geographic Reasoning

**Environment:** Kaggle Notebook (Python 3.12)

**Dependencies:** `minikanren`, `sympy`

**Files used:** `adjacent_states.txt`, `coastal_states.txt`

NotebookLink: https://www.kaggle.com/code/manishismt/week2-logic-exercise2

## 1. Context & Objective

Instead of writing imperative Python scripts filled with nested loops, sets, and `if/else` checks to query state borders, I used **declarative logic programming** via `minikanren`.

The goal here isn't to code the search algorithm myself. Instead, I define:

1. The **facts** (which state touches which, and which states are coastal).
    
2. The **logic variables** (`x`, `y`).
    
3. The **constraints** (e.g., $x$ must touch state $A$ AND state $B$).

Then I hand those rules over to Kanren’s unification engine, and it solves for the unknown variables dynamically.

## 2. Setup & Environment

First, I pulled in `minikanren` and `sympy`

Python

```
!pip install minikanren sympy
```

In the main script, I imported the specific tools needed for relational logic:

Python

```
import json
from kanren import run, fact, eq, Relation, var, conde

adjacent = Relation()
coastal = Relation()
```

- **`Relation()`**: Initializes empty relational predicates. Think of these as empty database tables that will hold binary/unary logical relations.
    
- **`var()`**: Creates logic variables ($x, y$). Kanren uses these as placeholders during evaluation to bind values that make a given condition `True`.
    
- **`fact()`**: Injects concrete ground truths into the relations.
    
## 3. Parsing the Data & Populating the Knowledge Base

The dataset paths on Kaggle were pointed directly to my uploaded input directory:

Python

```
file_coastal = '/kaggle/input/datasets/manishismt/statedata/coastal_states.txt'
file_adjacent = '/kaggle/input/datasets/manishismt/statedata/adjacent_states.txt'
```
### Coastal States

The coastal file is just a flat string of comma-separated state names. I read the file, split on commas, and stripped whitespace off each string so exact string matching wouldn't fail due to stray spaces or newline characters.

Python

```
with open(file_coastal, 'r') as f:
    line = f.read()
    coastal_states = line.split(',')

for state in coastal_states:
    fact(coastal, state.strip())
```

### Adjacent States

The `adjacent_states.txt` file is structured with the target state first (the `head`), followed by every state that touches its border (the `tail`).

I used list comprehension to split each non-empty line by commas, checking `line[0].isalpha()` to skip any blank lines or malformed data. Then I unpacked the list into `head` and `tail`, looping over the tail elements to register every border relationship into the `adjacent` relation.

Python

```
with open(file_adjacent, 'r') as f:
    adjlist = [line.strip().split(',') for line in f if line and line[0].isalpha()]

for l in adjlist:
    head, tail = l[0].strip(), l[1:]
    for state in tail:
        fact(adjacent, head, state.strip())
```

Finally, I declared my logic variables:

Python

```
x = var()
y = var()
```

## 4. Lab Queries & Outputs

### Query 1: Is Nevada adjacent to Louisiana?

A simple check to see if the relation holds between two concrete entities. If Kanren yields a result, it returns a non-empty tuple (evaluated as `Yes`); otherwise, it returns an empty tuple (`No`).

Python

```
output = run(0, x, adjacent('Nevada', 'Louisiana'))

print('\nIs Nevada adjacent to Louisiana?:')
print('Yes' if len(output) else 'No')
```

- **Result:** `No`

### Query 2: States adjacent to Oregon

Here, `x` is an unknown variable. Kanren searches the knowledge base for every `x` that makes `adjacent('Oregon', x)` evaluate to `True`.

Python

```
output = run(0, x, adjacent('Oregon', x))

print('\nList of states adjacent to Oregon:')
for item in output:
    print(item)
```

- **Result:**
      
    - `Idaho`
        
    - `California`
        
    - `Washington`
        
    - `Nevada`
        
### Query 3: Coastal states adjacent to Mississippi

This query requires **conjunction** (logical AND). By passing multiple goals inside `run()`, Kanren forces $x$ to satisfy both `adjacent('Mississippi', x)` AND `coastal(x)`.

Python

```
output = run(0, x, adjacent('Mississippi', x), coastal(x))

print('\nList of coastal states adjacent to Mississippi:')
for item in output:
    print(item)
```

- **Result:**
    - `Alabama`
        
    - `Louisiana`
        
### Query 4: Seven states that border a coastal state

Here, both `x` and `y` are logic variables. `y` represents an arbitrary coastal state, and `x` is the state bordering `y`. Setting `n = 7` tells `run()` to halt once it finds the first 7 matching bindings for `x`.

Python

```
n = 7
output = run(n, x, coastal(y), adjacent(x, y))

print('\nList of ' + str(n) + ' states that border a coastal state:')
for item in output:
    print(item)
```

- **Result:**
    
    - `Arkansas`
        
    - `Rhode Island`
        
    - `Washington`
        
    - `New York`
        
    - `Maine`
        
    - `Alabama`
        
    - `Wisconsin`
        

### Query 5: States adjacent to both Arkansas and Kentucky

Passing the same logic variable `x` to two separate `adjacent` goals forces the solver to find states that share a border with both Arkansas and Kentucky simultaneously.


Python

```
output = run(
    0,
    x,
    adjacent('Arkansas', x),
    adjacent('Kentucky', x)
)

print('\nList of states that are adjacent to Arkansas and Kentucky:')
for item in output:
    print(item)
```

- **Result:**
    
    - `Tennessee`
        
    - `Missouri`

## 5. Additional Custom Queries

To test the relation limits further, I added 5 additional queries combining single-variable lookups, conjunctions, and boolean checks.

### Additional Query 1: States adjacent to California

Python

```
x = var()
output = run(0, x, adjacent('California', x))
```

- **Result:** `Arizona`, `Nevada`, `Oregon`
    
### Additional Query 2: Coastal states adjacent to California

Python

```
x = var()
output = run(0, x, adjacent('California', x), coastal(x))
```

- **Result:** `Oregon` 

### Additional Query 3: Is Texas adjacent to Louisiana?

Python

```
output = run(0, x, adjacent('Texas', 'Louisiana'))
print('Yes' if len(output) else 'No')
```

- **Result:** `Yes`
    
### Additional Query 4: Coastal states adjacent to Texas

Python

```
x = var()
output = run(0, x, adjacent('Texas', x), coastal(x))
```

- **Result:** `Louisiana`
### Additional Query 5: States adjacent to both California and Nevada

Python

```
x = var()
output = run(
    0,
    x,
    adjacent('California', x),
    adjacent('Nevada', x)
)
```

- **Result:** `Arizona`, `Oregon`
    
## Key Takeaways

1. **Unification over Iteration:** Instead of manually filtering datasets with nested Python loops, logic programming lets me declare _what_ relations exist and lets Kanren handle the pathfinding and variable matching.
    
2. **Goal Conjunction:** Comma-separated goals inside `run()` act as a implicit logical `AND`. Variable bindings must satisfy every condition simultaneously to be returned in the output.
    
3. **Data Formatting Matters:** Text files need clean parsing (`.strip()`) before hitting `fact()`. Stray spaces or trailing line breaks create separate string keys, which silently breaks unification lookups.


NotebookLink: https://www.kaggle.com/code/manishismt/week2-logic-exercise2