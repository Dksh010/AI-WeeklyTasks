
# **Exercise 2:** **Geographic Logic Reasoning**

**Author:** Manish Kumar Paswan
**Environment:** Kaggle Notebook
**Topic:** Geographic Logic Reasoning with `kanren`
Notebook Link: https://www.kaggle.com/code/manishismt/week2-logic-exercise2

## What I Built & Why

Instead of writing iterative loops or hardcoded `if/else` checks to filter state boundaries, I used **declarative logic programming** to reason about US geographic data.

I set up a relational database using `kanren`, fed it raw text datasets for border adjacencies and coastal lines, and declared logical constraints. The engine evaluates these constraints dynamically to answer complex spatial queries.
  

## Step 1: Environment Setup & Core Dependencies

I started by installing `minikanren` alongside its symbolic computation dependency, `sympy`.

Python

```
!pip install minikanren sympy
```

- **What it does:** Adds the `minikanren` engine to Python's environment.
    
- **Why I did it:** Python doesn't support unification or goal-evaluation out of the box; `minikanren` provides the engine needed to resolve relational logic queries.
    
## Step 2: Defining Core Relations & Logic Operators

Next, I imported the required modules and declared my ground relations.

Python

```
import re
from kanren import Relation, fact, run, var, conde

adjacent = Relation()
coastal = Relation()
```

- **`Relation()`**: Constructs empty relational predicates (`adjacent` and `coastal`) to hold my ground truths.
    
- **`fact()`**: Adds individual tuples into the knowledge base.
    
- **`var()`**: Declares logic variables that `kanren` solves for during evaluation.
    
- **`conde()`**: Handles logical goal combinations (acting like **AND** when grouping goals inside a tuple).

## Step 3: Parsing & Loading the Knowledge Base

The dataset files had specific structural quirks: `adjacent_states.txt` listed the primary state first followed by all its neighbors on a single line, while `coastal_states.txt` listed coastal regions.

Python

```
# 1. Parsing adjacent states dataset
with open("/kaggle/input/datasets/manishismt/statedata/adjacent_states.txt", "r") as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
            
        states = [s.strip() for s in line.split(",") if s.strip()]
        
        if len(states) > 1:
            main_state = states[0]
            neighbors = states[1:]
            
            for neighbor in neighbors:
                fact(adjacent, main_state, neighbor)

# 2. Parsing coastal states dataset
with open("/kaggle/input/datasets/manishismt/statedata/coastal_states.txt", "r") as f:
    content = f.read()
    raw_states = content.replace("\n", ",").split(",")
    for state in raw_states:
        clean_state = state.strip()
        if clean_state:
            fact(coastal, clean_state)

print("Knowledge Base successfully loaded!")
```

- **What I did:** Extracted the head item as the `main_state` and iterated over the tail (`neighbors`), populating facts individually using `fact(adjacent, main_state, neighbor)`.
    
- **Why I did it:** Standardizing strings and stripping whitespace prevents silent lookup mismatches during query evaluation.
    

## Step 4: Verification & Diagnostic Check

Before running the main logic queries, I wrote a test assertion to confirm the knowledge base populated correctly.

Python

```
x = var()

adj_test = run(0, x, adjacent("Oregon", x))
print(f"States adjacent to Oregon found: {list(adj_test)}")

coast_test = run(0, x, coastal(x))
print(f"Total coastal states registered: {len(coast_test)}")
```

- **Output:**
    - `States adjacent to Oregon found: ['Washington', 'California', 'Idaho', 'Nevada']`
        
    - `Total coastal states registered: 21`
        
## Step 5: Expressing Rules & Running Queries

I defined two goal functions to wrap my logical relations cleanly.

Python

```
def is_adjacent(x, y):
    return adjacent(x, y)

def is_coastal_and_adjacent(x, y):
    return conde((coastal(x), adjacent(x, y)))
```

### Query 1: States Adjacent to Nevada

Python

```
x = var()
output1 = run(0, x, is_adjacent(x, "Nevada"))

print("States adjacent to Nevada:")
for state in sorted(set(output1)):
    print(f"- {state}")
```

- **How it works:** Asks the engine to unify `x` with any state that satisfies `adjacent(x, "Nevada")`.
    
- **Output:**
    - Arizona
        
    - California
        
    - Idaho
        
    - Oregon
        
    - Utah
        
### Query 2: Coastal States Adjacent to Pennsylvania

Python

```
x = var()
output2 = run(0, x, is_coastal_and_adjacent(x, "Pennsylvania"))

print("Coastal states adjacent to Pennsylvania:")
for state in sorted(set(output2)):
    print(f"- {state}")
```

- **How it works:** Evaluates the conjunction inside `conde`: `x` must be registered in `coastal(x)` **AND** share a border via `adjacent(x, "Pennsylvania")`.
    
- **Output:**
    - Delaware
        
    - Maryland
        
    - New Jersey
        
    - New York
        
### Query 3: States Sharing Borders with Both Nevada & Oregon

Python

```
x = var()
output3 = run(0, x, is_adjacent(x, "Nevada"), is_adjacent(x, "Oregon"))

print("States adjacent to BOTH Nevada and Oregon:")
for state in sorted(set(output3)):
    print(f"- {state}")
```

- **How it works:** Passes two goal expressions directly into `run()`. `kanren` treats multiple comma-separated goal parameters as a logical **AND**, finding entities that satisfy both constraints simultaneously.
    
- **Output:**
    - California
        
    - Idaho
    
Notebook Link: https://www.kaggle.com/code/manishismt/week2-logic-exercise2
