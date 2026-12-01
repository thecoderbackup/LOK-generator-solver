# Puzzle Solutions

## Game Description

Given a board, you must transform all symbols into #. To do this, find the word "LOK", which can be horizontal or vertical, and also backwards (i.e., "KOL" is also valid!). Every time you find a word, you must sacrifice a letter and transform it into # as well.

If there is a # in the middle of the word, you can ignore it, i.e., L#OK is also a valid word.

Your goal is to transform the entire board into #.

Remember that if you transform the entire board and have pending sacrifices, it means it is not a valid solution!

# Puzzle 1

## Generated Puzzle

```
J J K O L
K L O K K
O K O L L
L L O O K
# J K L K
```

## Solution

```
J J K O L
K L O K K
O K O L L
L L O O K
# J K L K
```

### Step 1

Start: (1, 0), End: (3, 0), Sacrifice: (4, 4)

```
J J K O L
# L O K K
# K O L L
# L O O K
# J K L #
```

### Step 2

Start: (2, 1), End: (2, 3), Sacrifice: (4, 2)

```
J J K O L
# L O K K
# # # # L
# L O O K
# J # L #
```

### Step 3

Start: (0, 2), End: (0, 4), Sacrifice: (2, 4)

```
J J # # #
# L O K K
# # # # #
# L O O K
# J # L #
```

### Step 4

Start: (1, 3), End: (4, 3), Sacrifice: (0, 1)

```
J # # # #
# L O # K
# # # # #
# L O # K
# J # # #
```

### Step 5

Start: (1, 1), End: (1, 4), Sacrifice: (0, 0)

```
# # # # #
# # # # #
# # # # #
# L O # K
# J # # #
```

### Step 6

Start: (3, 1), End: (3, 4), Sacrifice: (4, 1)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 2

## Generated Puzzle

```
K O J # K
L L L L O
O O J O L
K K O K L
K K K O L
```

## Solution

```
K O J # K
L L L L O
O O J O L
K K O K L
K K K O L
```

### Step 1

Start: (1, 3), End: (3, 3), Sacrifice: (4, 0)

```
K O J # K
L L L # O
O O J # L
K K O # L
# K K O L
```

### Step 2

Start: (0, 4), End: (2, 4), Sacrifice: (2, 2)

```
K O J # #
L L L # #
O O # # #
K K O # L
# K K O L
```

### Step 3

Start: (3, 1), End: (3, 4), Sacrifice: (0, 1)

```
K # J # #
L L L # #
O O # # #
K # # # #
# K K O L
```

### Step 4

Start: (4, 2), End: (4, 4), Sacrifice: (0, 0)

```
# # J # #
L L L # #
O O # # #
K # # # #
# K # # #
```

### Step 5

Start: (1, 0), End: (3, 0), Sacrifice: (1, 2)

```
# # J # #
# L # # #
# O # # #
# # # # #
# K # # #
```

### Step 6

Start: (1, 1), End: (4, 1), Sacrifice: (0, 2)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 3

## Generated Puzzle

```
L L K O L O K
K K O K K O L
O O O O L O K
L L K L O L J
O O K K L O K
J K J L J # O
K K O L K O L
```

## Solution

```
L L K O L O K
K K O K K O L
O O O O L O K
L L K L O L J
O O K K L O K
J K J L J # O
K K O L K O L
```

### Step 1

Start: (4, 4), End: (4, 6), Sacrifice: (3, 3)

```
L L K O L O K
K K O K K O L
O O O O L O K
L L K # O L J
O O K K # # #
J K J L J # O
K K O L K O L
```

### Step 2

Start: (2, 4), End: (2, 6), Sacrifice: (5, 4)

```
L L K O L O K
K K O K K O L
O O O O # # #
L L K # O L J
O O K K # # #
J K J L # # O
K K O L K O L
```

### Step 3

Start: (1, 0), End: (3, 0), Sacrifice: (1, 2)

```
L L K O L O K
# K # K K O L
# O O O # # #
# L K # O L J
O O K K # # #
J K J L # # O
K K O L K O L
```

### Step 4

Start: (1, 4), End: (1, 6), Sacrifice: (4, 3)

```
L L K O L O K
# K # K # # #
# O O O # # #
# L K # O L J
O O K # # # #
J K J L # # O
K K O L K O L
```

### Step 5

Start: (1, 1), End: (3, 1), Sacrifice: (3, 6)

```
L L K O L O K
# # # K # # #
# # O O # # #
# # K # O L #
O O K # # # #
J K J L # # O
K K O L K O L
```

### Step 6

Start: (6, 4), End: (6, 6), Sacrifice: (5, 6)

```
L L K O L O K
# # # K # # #
# # O O # # #
# # K # O L #
O O K # # # #
J K J L # # #
K K O L # # #
```

### Step 7

Start: (0, 2), End: (0, 4), Sacrifice: (5, 0)

```
L L # # # O K
# # # K # # #
# # O O # # #
# # K # O L #
O O K # # # #
# K J L # # #
K K O L # # #
```

### Step 8

Start: (1, 3), End: (5, 3), Sacrifice: (5, 1)

```
L L # # # O K
# # # # # # #
# # O # # # #
# # K # O L #
O O K # # # #
# # J # # # #
K K O L # # #
```

### Step 9

Start: (0, 0), End: (6, 0), Sacrifice: (2, 2)

```
# L # # # O K
# # # # # # #
# # # # # # #
# # K # O L #
# O K # # # #
# # J # # # #
# K O L # # #
```

### Step 10

Start: (3, 2), End: (3, 5), Sacrifice: (4, 1)

```
# L # # # O K
# # # # # # #
# # # # # # #
# # # # # # #
# # K # # # #
# # J # # # #
# K O L # # #
```

### Step 11

Start: (0, 1), End: (0, 6), Sacrifice: (5, 2)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # K # # # #
# # # # # # #
# K O L # # #
```

### Step 12

Start: (6, 1), End: (6, 3), Sacrifice: (4, 2)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 4

## Generated Puzzle

```
L L J J K L
O O K O K L
O L O O O K
K L O K L K
O K K O O L
K J K O L L
```

## Solution

```
L L J J K L
O O K O K L
O L O O O K
K L O K L K
O K K O O L
K J K O L L
```

### Step 1

Start: (1, 4), End: (3, 4), Sacrifice: (2, 2)

```
L L J J K L
O O K O # L
O L # O # K
K L O K # K
O K K O O L
K J K O L L
```

### Step 2

Start: (3, 1), End: (3, 3), Sacrifice: (5, 0)

```
L L J J K L
O O K O # L
O L # O # K
K # # # # K
O K K O O L
# J K O L L
```

### Step 3

Start: (0, 4), End: (5, 4), Sacrifice: (3, 5)

```
L L J J # L
O O K O # L
O L # O # K
K # # # # #
O K K O # L
# J K O # L
```

### Step 4

Start: (2, 1), End: (2, 5), Sacrifice: (0, 2)

```
L L # J # L
O O K O # L
O # # # # #
K # # # # #
O K K O # L
# J K O # L
```

### Step 5

Start: (1, 2), End: (1, 5), Sacrifice: (4, 0)

```
L L # J # L
O O # # # #
O # # # # #
K # # # # #
# K K O # L
# J K O # L
```

### Step 6

Start: (5, 2), End: (5, 5), Sacrifice: (5, 1)

```
L L # J # L
O O # # # #
O # # # # #
K # # # # #
# K K O # L
# # # # # #
```

### Step 7

Start: (4, 2), End: (4, 5), Sacrifice: (0, 3)

```
L L # # # L
O O # # # #
O # # # # #
K # # # # #
# K # # # #
# # # # # #
```

### Step 8

Start: (0, 1), End: (4, 1), Sacrifice: (1, 0)

```
L # # # # L
# # # # # #
O # # # # #
K # # # # #
# # # # # #
# # # # # #
```

### Step 9

Start: (0, 0), End: (3, 0), Sacrifice: (0, 5)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 5

## Generated Puzzle

```
K O J O O L K
O O K O J L J
K L K L O K O
O O O L K O L
K O L O K L L
K K O K O # L
L J K O L L L
```

## Solution

```
K O J O O L K
O O K O J L J
K L K L O K O
O O O L K O L
K O L O K L L
K K O K O # L
L J K O L L L
```

### Step 1

Start: (3, 3), End: (5, 3), Sacrifice: (4, 6)

```
K O J O O L K
O O K O J L J
K L K L O K O
O O O # K O L
K O L # K L #
K K O # O # L
L J K O L L L
```

### Step 2

Start: (2, 2), End: (4, 2), Sacrifice: (0, 4)

```
K O J O # L K
O O K O J L J
K L # L O K O
O O # # K O L
K O # # K L #
K K O # O # L
L J K O L L L
```

### Step 3

Start: (4, 4), End: (6, 4), Sacrifice: (0, 2)

```
K O # O # L K
O O K O J L J
K L # L O K O
O O # # K O L
K O # # # L #
K K O # # # L
L J K O # L L
```

### Step 4

Start: (4, 0), End: (4, 5), Sacrifice: (5, 0)

```
K O # O # L K
O O K O J L J
K L # L O K O
O O # # K O L
# # # # # # #
# K O # # # L
L J K O # L L
```

### Step 5

Start: (2, 1), End: (5, 1), Sacrifice: (1, 0)

```
K O # O # L K
# O K O J L J
K # # L O K O
O # # # K O L
# # # # # # #
# # O # # # L
L J K O # L L
```

### Step 6

Start: (6, 2), End: (6, 5), Sacrifice: (6, 6)

```
K O # O # L K
# O K O J L J
K # # L O K O
O # # # K O L
# # # # # # #
# # O # # # L
L J # # # # #
```

### Step 7

Start: (2, 3), End: (2, 5), Sacrifice: (6, 1)

```
K O # O # L K
# O K O J L J
K # # # # # O
O # # # K O L
# # # # # # #
# # O # # # L
L # # # # # #
```

### Step 8

Start: (3, 4), End: (3, 6), Sacrifice: (1, 6)

```
K O # O # L K
# O K O J L #
K # # # # # O
O # # # # # #
# # # # # # #
# # O # # # L
L # # # # # #
```

### Step 9

Start: (2, 0), End: (6, 0), Sacrifice: (1, 4)

```
K O # O # L K
# O K O # L #
# # # # # # O
# # # # # # #
# # # # # # #
# # O # # # L
# # # # # # #
```

### Step 10

Start: (1, 2), End: (1, 5), Sacrifice: (0, 3)

```
K O # # # L K
# O # # # # #
# # # # # # O
# # # # # # #
# # # # # # #
# # O # # # L
# # # # # # #
```

### Step 11

Start: (0, 0), End: (0, 5), Sacrifice: (5, 2)

```
# # # # # # K
# O # # # # #
# # # # # # O
# # # # # # #
# # # # # # #
# # # # # # L
# # # # # # #
```

### Step 12

Start: (0, 6), End: (5, 6), Sacrifice: (1, 1)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 6

## Generated Puzzle

```
O L O J K O
L K O L L K
O L O K O O
J K J J L L
L K O L O K
K L O K K K
```

## Solution

```
O L O J K O
L K O L L K
O L O K O O
J K J J L L
L K O L O K
K L O K K K
```

### Step 1

Start: (4, 1), End: (4, 3), Sacrifice: (3, 0)

```
O L O J K O
L K O L L K
O L O K O O
# K J J L L
L # # # O K
K L O K K K
```

### Step 2

Start: (2, 1), End: (2, 3), Sacrifice: (0, 5)

```
O L O J K #
L K O L L K
O # # # O O
# K J J L L
L # # # O K
K L O K K K
```

### Step 3

Start: (4, 0), End: (4, 5), Sacrifice: (3, 4)

```
O L O J K #
L K O L L K
O # # # O O
# K J J # L
# # # # # #
K L O K K K
```

### Step 4

Start: (1, 1), End: (1, 3), Sacrifice: (0, 3)

```
O L O # K #
L # # # L K
O # # # O O
# K J J # L
# # # # # #
K L O K K K
```

### Step 5

Start: (1, 4), End: (5, 4), Sacrifice: (3, 3)

```
O L O # K #
L # # # # K
O # # # # O
# K J # # L
# # # # # #
K L O K # K
```

### Step 6

Start: (1, 0), End: (5, 0), Sacrifice: (0, 0)

```
# L O # K #
# # # # # K
# # # # # O
# K J # # L
# # # # # #
# L O K # K
```

### Step 7

Start: (5, 1), End: (5, 3), Sacrifice: (5, 5)

```
# L O # K #
# # # # # K
# # # # # O
# K J # # L
# # # # # #
# # # # # #
```

### Step 8

Start: (1, 5), End: (3, 5), Sacrifice: (3, 2)

```
# L O # K #
# # # # # #
# # # # # #
# K # # # #
# # # # # #
# # # # # #
```

### Step 9

Start: (0, 1), End: (0, 4), Sacrifice: (3, 1)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 7

## Generated Puzzle

```
L K J K K L K
L O K L O K O
O J O O J O L
K L L L K K K
O K O L L O O
L L O K O L L
L K O L K # J
```

## Solution

```
L K J K K L K
L O K L O K O
O J O O J O L
K L L L K K K
O K O L L O O
L L O K O L L
L K O L K # J
```

### Step 1

Start: (4, 1), End: (4, 3), Sacrifice: (5, 5)

```
L K J K K L K
L O K L O K O
O J O O J O L
K L L L K K K
O # # # L O O
L L O K O # L
L K O L K # J
```

### Step 2

Start: (1, 3), End: (1, 5), Sacrifice: (1, 0)

```
L K J K K L K
# O K # # # O
O J O O J O L
K L L L K K K
O # # # L O O
L L O K O # L
L K O L K # J
```

### Step 3

Start: (5, 1), End: (5, 3), Sacrifice: (4, 5)

```
L K J K K L K
# O K # # # O
O J O O J O L
K L L L K K K
O # # # L # O
L # # # O # L
L K O L K # J
```

### Step 4

Start: (0, 3), End: (3, 3), Sacrifice: (4, 0)

```
L K J # K L K
# O K # # # O
O J O # J O L
K L L # K K K
# # # # L # O
L # # # O # L
L K O L K # J
```

### Step 5

Start: (0, 5), End: (3, 5), Sacrifice: (2, 1)

```
L K J # K # K
# O K # # # O
O # O # J # L
K L L # K # K
# # # # L # O
L # # # O # L
L K O L K # J
```

### Step 6

Start: (6, 1), End: (6, 3), Sacrifice: (0, 2)

```
L K # # K # K
# O K # # # O
O # O # J # L
K L L # K # K
# # # # L # O
L # # # O # L
L # # # K # J
```

### Step 7

Start: (0, 6), End: (2, 6), Sacrifice: (5, 0)

```
L K # # K # #
# O K # # # #
O # O # J # #
K L L # K # K
# # # # L # O
# # # # O # L
L # # # K # J
```

### Step 8

Start: (0, 0), End: (3, 0), Sacrifice: (0, 4)

```
# K # # # # #
# O K # # # #
# # O # J # #
# L L # K # K
# # # # L # O
# # # # O # L
L # # # K # J
```

### Step 9

Start: (4, 4), End: (6, 4), Sacrifice: (2, 4)

```
# K # # # # #
# O K # # # #
# # O # # # #
# L L # K # K
# # # # # # O
# # # # # # L
L # # # # # J
```

### Step 10

Start: (3, 6), End: (5, 6), Sacrifice: (3, 4)

```
# K # # # # #
# O K # # # #
# # O # # # #
# L L # # # #
# # # # # # #
# # # # # # #
L # # # # # J
```

### Step 11

Start: (0, 1), End: (3, 1), Sacrifice: (6, 6)

```
# # # # # # #
# # K # # # #
# # O # # # #
# # L # # # #
# # # # # # #
# # # # # # #
L # # # # # #
```

### Step 12

Start: (1, 2), End: (3, 2), Sacrifice: (6, 0)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 8

## Generated Puzzle

```
K L O K #
J L O K K
L O K J O
O L O K L
K O L L L
```

## Solution

```
K L O K #
J L O K K
L O K J O
O L O K L
K O L L L
```

### Step 1

Start: (3, 1), End: (3, 3), Sacrifice: (0, 0)

```
# L O K #
J L O K K
L O K J O
O # # # L
K O L L L
```

### Step 2

Start: (1, 1), End: (1, 3), Sacrifice: (4, 2)

```
# L O K #
J # # # K
L O K J O
O # # # L
K O # L L
```

### Step 3

Start: (4, 0), End: (4, 3), Sacrifice: (3, 0)

```
# L O K #
J # # # K
L O K J O
# # # # L
# # # # L
```

### Step 4

Start: (1, 4), End: (3, 4), Sacrifice: (4, 4)

```
# L O K #
J # # # #
L O K J #
# # # # #
# # # # #
```

### Step 5

Start: (0, 1), End: (0, 3), Sacrifice: (2, 3)

```
# # # # #
J # # # #
L O K # #
# # # # #
# # # # #
```

### Step 6

Start: (2, 0), End: (2, 2), Sacrifice: (1, 0)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 9

## Generated Puzzle

```
O L O O K
# K K L K
K O O O K
O L L K O
J K O L L
```

## Solution

```
O L O O K
# K K L K
K O O O K
O L L K O
J K O L L
```

### Step 1

Start: (1, 1), End: (3, 1), Sacrifice: (4, 0)

```
O L O O K
# # K L K
K # O O K
O # L K O
# K O L L
```

### Step 2

Start: (2, 4), End: (4, 4), Sacrifice: (0, 3)

```
O L O # K
# # K L K
K # O O #
O # L K #
# K O L #
```

### Step 3

Start: (1, 3), End: (3, 3), Sacrifice: (1, 4)

```
O L O # K
# # K # #
K # O # #
O # L # #
# K O L #
```

### Step 4

Start: (0, 1), End: (0, 4), Sacrifice: (0, 0)

```
# # # # #
# # K # #
K # O # #
O # L # #
# K O L #
```

### Step 5

Start: (1, 2), End: (3, 2), Sacrifice: (2, 0)

```
# # # # #
# # # # #
# # # # #
O # # # #
# K O L #
```

### Step 6

Start: (4, 1), End: (4, 3), Sacrifice: (3, 0)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 10

## Generated Puzzle

```
L O K J J
L L O K O
K L J L K
O O # O O
L K J K L
```

## Solution

```
L O K J J
L L O K O
K L J L K
O O # O O
L K J K L
```

### Step 1

Start: (2, 1), End: (4, 1), Sacrifice: (1, 0)

```
L O K J J
# L O K O
K # J L K
O # # O O
L # J K L
```

### Step 2

Start: (2, 0), End: (4, 0), Sacrifice: (1, 4)

```
L O K J J
# L O K #
# # J L K
# # # O O
# # J K L
```

### Step 3

Start: (0, 0), End: (0, 2), Sacrifice: (4, 2)

```
# # # J J
# L O K #
# # J L K
# # # O O
# # # K L
```

### Step 4

Start: (2, 3), End: (4, 3), Sacrifice: (0, 4)

```
# # # J #
# L O K #
# # J # K
# # # # O
# # # # L
```

### Step 5

Start: (2, 4), End: (4, 4), Sacrifice: (2, 2)

```
# # # J #
# L O K #
# # # # #
# # # # #
# # # # #
```

### Step 6

Start: (1, 1), End: (1, 3), Sacrifice: (0, 3)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

