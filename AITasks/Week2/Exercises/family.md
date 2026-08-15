# **Exercise 1:** **Family Tree Knowledge Base**

**Author:** Manish Kumar Paswan
**Module:** Artificial Intelligence
**Environment:** Kaggle Notebook
**Topic:** Logic Programming with `kanren` / `minikanren`
Notebook Link: https://www.kaggle.com/code/manishismt/family

## Step 1: Setting Up the Logic Engine

I started by installing `minikanren`, which equips Python with relational logic capabilities similar to Prolog.

Python

```
!pip install sympy minikanren
```

- **What it does:** Installs the logic programming library (`minikanren`) along with its mathematical dependency (`sympy`).
    
- **Why I did it:** Python doesn't support logic unification natively; this package allows me to declare relations and solve for unknown variables automatically.
## Step 2: Defining Core Relations & Importing Modules

Next, I imported the key tools from `kanren` and set up my primary relation types.

Python

```
import json
from kanren import Relation, conde, facts, run, var

father = Relation()
mother = Relation()
```

- **`Relation()`**: Initializes new relational predicates (`father` and `mother`) so the engine knows how to store ground truths.
    
- **`var()`**: Creates logic variables—placeholders that the engine fills in when searching for solutions.
    
- **`conde()`**: Acts as a logical operator (functioning like **OR** when given separate lists, and **AND** within a list).
    
## Step 3: Teaching the Engine Family Rules

I created helper functions to model real-world family relationships declaratively.

Python

```
def parent(x, y):
    return conde([father(x, y)], [mother(x, y)])

def grandparent(x, y):
    temp = var()
    return conde((parent(x, temp), parent(temp, y)))

def sibling(x, y):
    temp = var()
    return conde((parent(temp, x), parent(temp, y)))

def uncle(x, y):
    temp = var()
    return conde((father(temp, x), grandparent(temp, y)))

def spouse(x, y):
    temp = var()
    return conde((parent(x, temp), parent(y, temp)))
```

- **`parent(x, y)`**: States that `x` is the parent of `y` if `x` is either the father **OR** mother of `y`.
    
- **`grandparent(x, y)`**: Uses an intermediate variable `temp` where `x` is parent to `temp`, and `temp` is parent to `y`.
    
- **`sibling(x, y)`**: States that `x` and `y` are siblings if they share a common parent `temp`.
    
- **`spouse(x, y)`**: Infers that `x` and `y` are spouses if they share at least one common child `temp`.
## Step 4: Loading the Knowledge Base

I loaded my custom `relationships.json` file from my Kaggle input directory and registered every fact into the logic environment.

Python

```
with open("/kaggle/input/datasets/manishismt/relationships/relationships.json") as f:
    d = json.loads(f.read())

for item in d["father"]:
    facts(father, (list(item.keys())[0], list(item.values())[0]))

for item in d["mother"]:
    facts(mother, (list(item.keys())[0], list(item.values())[0]))
```

- **What it does:** Reads the raw JSON objects and uses `facts()` to register every parent-child pair into the engine.
    
- **Why I did it:** The logic engine requires ground facts to reason over; this step feeds the entire dataset into memory.
    
## Step 5: Querying the Knowledge Base & Results

With my rules and facts ready, I executed queries to get the answers.
### 1. Finding David's Siblings

Python

```
x = var()
output = run(0, x, sibling("David", x))

print("David's siblings are:")
for person in set(output):
    if person != "David":
        print(f"- {person}")
```

- **What I did:** Asked `kanren` to find all `x` where `sibling("David", x)` holds true. I filtered out duplicate hits and self-matches (since a person shares parents with themselves).
    
- **Results:** `Adam`, `William`
    

### 2. Finding Tiffany's Uncles
  
Python

```
x = var()
output = run(0, x, uncle(x, "Tiffany"))

print("Tiffany's uncles are:")
for person in set(output):
    print(f"- {person}")
```

- **What I did:** Queried for all individuals `x` who satisfy the `uncle` predicate for `Tiffany`.
    
- **Results:** `Adam`, `William`, `David`

### 3. Finding All Spouses

Python

```
x, y = var(), var()
output = run(0, (x, y), spouse(x, y))

spouses = set()
for person1, person2 in output:
    if person1 != person2 and (person2, person1) not in spouses:
        spouses.add((person1, person2))

print("Spouses found:")
for p1, p2 in spouses:
    print(f"- {p1} and {p2}")
```

- **What I did:** Asked the engine to search for all pairs `(x, y)` who share a child, using a `set()` filter to eliminate self-pairings and reverse duplicates like `(y, x)`.
- **Results:**
    
    - `Olivia` and `David`
        
    - `Lily` and `Adam`
        
    - `Megan` and `John`
        
    - `Emma` and `William`

Notebook Link: https://www.kaggle.com/code/manishismt/family