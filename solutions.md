# Puzzle Solutions

## Game Description

Given a board, you must transform all symbols into #. To do this, find the word "LOK", which can be horizontal or vertical, and also backwards (i.e., "KOL" is also valid!). Every time you find a word, you must sacrifice a letter and transform it into # as well.

If there is a # in the middle of the word, you can ignore it, i.e., L#OK is also a valid word.

Your goal is to transform the entire board into #.

Remember that if you transform the entire board and have pending sacrifices, it means it is not a valid solution!

# Puzzle 1

## Generated Puzzle

```
L J K O K
O K O L L
J L O O K
J K L J O
K O L # K
```

## Solution

```
L J K O K
O K O L L
J L O O K
J K L J O
K O L # K
```

### Step 1

Start: (1, 1), End: (1, 3), Sacrifice: (3, 1)

```
L J K O K
O # # # L
J L O O K
J # L J O
K O L # K
```

### Step 2

Start: (0, 2), End: (3, 2), Sacrifice: (0, 1)

```
L # # O K
O # # # L
J L # O K
J # # J O
K O L # K
```

### Step 3

Start: (4, 0), End: (4, 2), Sacrifice: (1, 0)

```
L # # O K
# # # # L
J L # O K
J # # J O
# # # # K
```

### Step 4

Start: (2, 1), End: (2, 4), Sacrifice: (3, 3)

```
L # # O K
# # # # L
J # # # #
J # # # O
# # # # K
```

### Step 5

Start: (0, 0), End: (0, 4), Sacrifice: (3, 0)

```
# # # # #
# # # # L
J # # # #
# # # # O
# # # # K
```

### Step 6

Start: (1, 4), End: (4, 4), Sacrifice: (2, 0)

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
K O K K L O L
L O L O O K J
O O O K K L O
L L L O K O K
K O L L O O L
L O K J L K O
J O K J K # K
```

## Solution

```
K O K K L O L
L O L O O K J
O O O K K L O
L L L O K O K
K O L L O O L
L O K J L K O
J O K J K # K
```

### Step 1

Start: (4, 6), End: (6, 6), Sacrifice: (1, 5)

```
K O K K L O L
L O L O O # J
O O O K K L O
L L L O K O K
K O L L O O #
L O K J L K #
J O K J K # #
```

### Step 2

Start: (3, 2), End: (3, 4), Sacrifice: (6, 1)

```
K O K K L O L
L O L O O # J
O O O K K L O
L L # # # O K
K O L L O O #
L O K J L K #
J # K J K # #
```

### Step 3

Start: (5, 0), End: (5, 2), Sacrifice: (2, 3)

```
K O K K L O L
L O L O O # J
O O O # K L O
L L # # # O K
K O L L O O #
# # # J L K #
J # K J K # #
```

### Step 4

Start: (3, 1), End: (3, 6), Sacrifice: (2, 1)

```
K O K K L O L
L O L O O # J
O # O # K L O
L # # # # # #
K O L L O O #
# # # J L K #
J # K J K # #
```

### Step 5

Start: (2, 4), End: (5, 4), Sacrifice: (1, 6)

```
K O K K L O L
L O L O O # #
O # O # # L O
L # # # # # #
K O L L # O #
# # # J # K #
J # K J K # #
```

### Step 6

Start: (2, 5), End: (5, 5), Sacrifice: (1, 0)

```
K O K K L O L
# O L O O # #
O # O # # # O
L # # # # # #
K O L L # # #
# # # J # # #
J # K J K # #
```

### Step 7

Start: (4, 0), End: (4, 2), Sacrifice: (6, 3)

```
K O K K L O L
# O L O O # #
O # O # # # O
L # # # # # #
# # # L # # #
# # # J # # #
J # K # K # #
```

### Step 8

Start: (1, 2), End: (6, 2), Sacrifice: (0, 1)

```
K # K K L O L
# O # O O # #
O # # # # # O
L # # # # # #
# # # L # # #
# # # J # # #
J # # # K # #
```

### Step 9

Start: (0, 4), End: (6, 4), Sacrifice: (5, 3)

```
K # K K # O L
# O # O # # #
O # # # # # O
L # # # # # #
# # # L # # #
# # # # # # #
J # # # # # #
```

### Step 10

Start: (0, 0), End: (3, 0), Sacrifice: (1, 1)

```
# # K K # O L
# # # O # # #
# # # # # # O
# # # # # # #
# # # L # # #
# # # # # # #
J # # # # # #
```

### Step 11

Start: (0, 3), End: (4, 3), Sacrifice: (2, 6)

```
# # K # # O L
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
J # # # # # #
```

### Step 12

Start: (0, 2), End: (0, 6), Sacrifice: (6, 0)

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

# Puzzle 3

## Generated Puzzle

```
# L L O K
K O L L K
L K L J O
O K O J L
K L O K L
```

## Solution

```
# L L O K
K O L L K
L K L J O
O K O J L
K L O K L
```

### Step 1

Start: (1, 0), End: (1, 2), Sacrifice: (1, 3)

```
# L L O K
# # # # K
L K L J O
O K O J L
K L O K L
```

### Step 2

Start: (0, 2), End: (0, 4), Sacrifice: (2, 2)

```
# L # # #
# # # # K
L K # J O
O K O J L
K L O K L
```

### Step 3

Start: (2, 0), End: (4, 0), Sacrifice: (3, 3)

```
# L # # #
# # # # K
# K # J O
# K O # L
# L O K L
```

### Step 4

Start: (3, 1), End: (3, 4), Sacrifice: (2, 3)

```
# L # # #
# # # # K
# K # # O
# # # # #
# L O K L
```

### Step 5

Start: (4, 1), End: (4, 3), Sacrifice: (2, 1)

```
# L # # #
# # # # K
# # # # O
# # # # #
# # # # L
```

### Step 6

Start: (1, 4), End: (4, 4), Sacrifice: (0, 1)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 4

## Generated Puzzle

```
J K O L L
# J L O K
K K O L K
K K O L O
L L O K K
```

## Solution

```
J K O L L
# J L O K
K K O L K
K K O L O
L L O K K
```

### Step 1

Start: (0, 1), End: (0, 3), Sacrifice: (3, 0)

```
J # # # L
# J L O K
K K O L K
# K O L O
L L O K K
```

### Step 2

Start: (2, 1), End: (2, 3), Sacrifice: (2, 4)

```
J # # # L
# J L O K
K # # # #
# K O L O
L L O K K
```

### Step 3

Start: (3, 1), End: (3, 3), Sacrifice: (4, 0)

```
J # # # L
# J L O K
K # # # #
# # # # O
# L O K K
```

### Step 4

Start: (1, 2), End: (1, 4), Sacrifice: (2, 0)

```
J # # # L
# J # # #
# # # # #
# # # # O
# L O K K
```

### Step 5

Start: (0, 4), End: (4, 4), Sacrifice: (0, 0)

```
# # # # #
# J # # #
# # # # #
# # # # #
# L O K #
```

### Step 6

Start: (4, 1), End: (4, 3), Sacrifice: (1, 1)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 5

## Generated Puzzle

```
L K O K O L
J O L O K L
K K O L L K
K O L O L O
O L K O J L
L L K K O L
```

## Solution

```
L K O K O L
J O L O K L
K K O L L K
K O L O L O
O L K O J L
L L K K O L
```

### Step 1

Start: (2, 1), End: (4, 1), Sacrifice: (4, 2)

```
L K O K O L
J O L O K L
K # O L L K
K # L O L O
O # # O J L
L L K K O L
```

### Step 2

Start: (1, 2), End: (1, 4), Sacrifice: (3, 3)

```
L K O K O L
J O # # # L
K # O L L K
K # L # L O
O # # O J L
L L K K O L
```

### Step 3

Start: (2, 3), End: (5, 3), Sacrifice: (1, 5)

```
L K O K O L
J O # # # #
K # O # L K
K # L # L O
O # # # J L
L L K # O L
```

### Step 4

Start: (3, 0), End: (5, 0), Sacrifice: (1, 0)

```
L K O K O L
# O # # # #
K # O # L K
# # L # L O
# # # # J L
# L K # O L
```

### Step 5

Start: (5, 2), End: (5, 5), Sacrifice: (3, 2)

```
L K O K O L
# O # # # #
K # O # L K
# # # # L O
# # # # J L
# L # # # #
```

### Step 6

Start: (0, 3), End: (0, 5), Sacrifice: (0, 2)

```
L K # # # #
# O # # # #
K # O # L K
# # # # L O
# # # # J L
# L # # # #
```

### Step 7

Start: (2, 0), End: (2, 4), Sacrifice: (4, 4)

```
L K # # # #
# O # # # #
# # # # # K
# # # # L O
# # # # # L
# L # # # #
```

### Step 8

Start: (2, 5), End: (4, 5), Sacrifice: (0, 0)

```
# K # # # #
# O # # # #
# # # # # #
# # # # L #
# # # # # #
# L # # # #
```

### Step 9

Start: (0, 1), End: (5, 1), Sacrifice: (3, 4)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 6

## Generated Puzzle

```
K O L J L
K L O K K
K L O L L
L O K O O
O K # L K
```

## Solution

```
K O L J L
K L O K K
K L O L L
L O K O O
O K # L K
```

### Step 1

Start: (2, 1), End: (4, 1), Sacrifice: (3, 0)

```
K O L J L
K L O K K
K # O L L
# # K O O
O # # L K
```

### Step 2

Start: (2, 0), End: (2, 3), Sacrifice: (0, 2)

```
K O # J L
K L O K K
# # # # L
# # K O O
O # # L K
```

### Step 3

Start: (2, 4), End: (4, 4), Sacrifice: (0, 3)

```
K O # # L
K L O K K
# # # # #
# # K O #
O # # L #
```

### Step 4

Start: (1, 3), End: (4, 3), Sacrifice: (4, 0)

```
K O # # L
K L O # K
# # # # #
# # K # #
# # # # #
```

### Step 5

Start: (0, 0), End: (0, 4), Sacrifice: (1, 0)

```
# # # # #
# L O # K
# # # # #
# # K # #
# # # # #
```

### Step 6

Start: (1, 1), End: (1, 4), Sacrifice: (3, 2)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 7

## Generated Puzzle

```
L J O K K J O
K O L O O K L
L K O L K J O
J O # L K O L
O L K O O L K
K L O O L K K
K O O K L L K
```

## Solution

```
L J O K K J O
K O L O O K L
L K O L K J O
J O # L K O L
O L K O O L K
K L O O L K K
K O O K L L K
```

### Step 1

Start: (0, 3), End: (2, 3), Sacrifice: (2, 6)

```
L J O # K J O
K O L # O K L
L K O # K J #
J O # L K O L
O L K O O L K
K L O O L K K
K O O K L L K
```

### Step 2

Start: (3, 4), End: (3, 6), Sacrifice: (4, 6)

```
L J O # K J O
K O L # O K L
L K O # K J #
J O # L # # #
O L K O O L #
K L O O L K K
K O O K L L K
```

### Step 3

Start: (2, 4), End: (5, 4), Sacrifice: (0, 5)

```
L J O # K # O
K O L # O K L
L K O # # J #
J O # L # # #
O L K O # L #
K L O O # K K
K O O K L L K
```

### Step 4

Start: (4, 2), End: (4, 5), Sacrifice: (0, 6)

```
L J O # K # #
K O L # O K L
L K O # # J #
J O # L # # #
O L # # # # #
K L O O # K K
K O O K L L K
```

### Step 5

Start: (3, 3), End: (6, 3), Sacrifice: (2, 2)

```
L J O # K # #
K O L # O K L
L K # # # J #
J O # # # # #
O L # # # # #
K L O # # K K
K O O # L L K
```

### Step 6

Start: (2, 1), End: (4, 1), Sacrifice: (0, 1)

```
L # O # K # #
K O L # O K L
L # # # # J #
J # # # # # #
O # # # # # #
K L O # # K K
K O O # L L K
```

### Step 7

Start: (1, 2), End: (1, 5), Sacrifice: (6, 1)

```
L # O # K # #
K O # # # # L
L # # # # J #
J # # # # # #
O # # # # # #
K L O # # K K
K # O # L L K
```

### Step 8

Start: (0, 0), End: (0, 4), Sacrifice: (3, 0)

```
# # # # # # #
K O # # # # L
L # # # # J #
# # # # # # #
O # # # # # #
K L O # # K K
K # O # L L K
```

### Step 9

Start: (1, 0), End: (1, 6), Sacrifice: (6, 6)

```
# # # # # # #
# # # # # # #
L # # # # J #
# # # # # # #
O # # # # # #
K L O # # K K
K # O # L L #
```

### Step 10

Start: (5, 1), End: (5, 5), Sacrifice: (5, 6)

```
# # # # # # #
# # # # # # #
L # # # # J #
# # # # # # #
O # # # # # #
K # # # # # #
K # O # L L #
```

### Step 11

Start: (6, 0), End: (6, 4), Sacrifice: (6, 5)

```
# # # # # # #
# # # # # # #
L # # # # J #
# # # # # # #
O # # # # # #
K # # # # # #
# # # # # # #
```

### Step 12

Start: (2, 0), End: (5, 0), Sacrifice: (2, 5)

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
L K L O K
O K O K L
L O K O K
K K K L J
L # L O K
```

## Solution

```
L K L O K
O K O K L
L O K O K
K K K L J
L # L O K
```

### Step 1

Start: (0, 2), End: (0, 4), Sacrifice: (3, 4)

```
L K # # #
O K O K L
L O K O K
K K K L #
L # L O K
```

### Step 2

Start: (1, 3), End: (3, 3), Sacrifice: (3, 2)

```
L K # # #
O K O # L
L O K # K
K K # # #
L # L O K
```

### Step 3

Start: (2, 0), End: (2, 2), Sacrifice: (3, 1)

```
L K # # #
O K O # L
# # # # K
K # # # #
L # L O K
```

### Step 4

Start: (0, 0), End: (3, 0), Sacrifice: (0, 1)

```
# # # # #
# K O # L
# # # # K
# # # # #
L # L O K
```

### Step 5

Start: (1, 1), End: (1, 4), Sacrifice: (4, 0)

```
# # # # #
# # # # #
# # # # K
# # # # #
# # L O K
```

### Step 6

Start: (4, 2), End: (4, 4), Sacrifice: (2, 4)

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
J O # L O K O
L L L O K L K
K O O L J K O
L O K O K O L
L K J L O L K
O O L O K K J
K L O L O O K
```

## Solution

```
J O # L O K O
L L L O K L K
K O O L J K O
L O K O K O L
L K J L O L K
O O L O K K J
K L O L O O K
```

### Step 1

Start: (0, 3), End: (0, 5), Sacrifice: (0, 1)

```
J # # # # # O
L L L O K L K
K O O L J K O
L O K O K O L
L K J L O L K
O O L O K K J
K L O L O O K
```

### Step 2

Start: (1, 2), End: (3, 2), Sacrifice: (6, 2)

```
J # # # # # O
L L # O K L K
K O # L J K O
L O # O K O L
L K J L O L K
O O L O K K J
K L # L O O K
```

### Step 3

Start: (4, 1), End: (6, 1), Sacrifice: (5, 4)

```
J # # # # # O
L L # O K L K
K O # L J K O
L O # O K O L
L # J L O L K
O # L O # K J
K # # L O O K
```

### Step 4

Start: (4, 0), End: (6, 0), Sacrifice: (0, 0)

```
# # # # # # O
L L # O K L K
K O # L J K O
L O # O K O L
# # J L O L K
# # L O # K J
# # # L O O K
```

### Step 5

Start: (5, 2), End: (5, 5), Sacrifice: (6, 4)

```
# # # # # # O
L L # O K L K
K O # L J K O
L O # O K O L
# # J L O L K
# # # # # # J
# # # L # O K
```

### Step 6

Start: (1, 1), End: (1, 4), Sacrifice: (4, 2)

```
# # # # # # O
L # # # # L K
K O # L J K O
L O # O K O L
# # # L O L K
# # # # # # J
# # # L # O K
```

### Step 7

Start: (2, 0), End: (2, 3), Sacrifice: (1, 5)

```
# # # # # # O
L # # # # # K
# # # # J K O
L O # O K O L
# # # L O L K
# # # # # # J
# # # L # O K
```

### Step 8

Start: (2, 5), End: (4, 5), Sacrifice: (2, 4)

```
# # # # # # O
L # # # # # K
# # # # # # O
L O # O K # L
# # # L O # K
# # # # # # J
# # # L # O K
```

### Step 9

Start: (1, 6), End: (3, 6), Sacrifice: (3, 1)

```
# # # # # # O
L # # # # # #
# # # # # # #
L # # O K # #
# # # L O # K
# # # # # # J
# # # L # O K
```

### Step 10

Start: (6, 3), End: (6, 6), Sacrifice: (0, 6)

```
# # # # # # #
L # # # # # #
# # # # # # #
L # # O K # #
# # # L O # K
# # # # # # J
# # # # # # #
```

### Step 11

Start: (4, 3), End: (4, 6), Sacrifice: (5, 6)

```
# # # # # # #
L # # # # # #
# # # # # # #
L # # O K # #
# # # # # # #
# # # # # # #
# # # # # # #
```

### Step 12

Start: (3, 0), End: (3, 4), Sacrifice: (1, 0)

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

# Puzzle 10

## Generated Puzzle

```
K O L L L L
J J L K O O
K K O L O L
L L O O K K
O J K K O L
K K O L K K
```

## Solution

```
K O L L L L
J J L K O O
K K O L O L
L L O O K K
O J K K O L
K K O L K K
```

### Step 1

Start: (2, 1), End: (2, 3), Sacrifice: (5, 5)

```
K O L L L L
J J L K O O
K # # # O L
L L O O K K
O J K K O L
K K O L K #
```

### Step 2

Start: (3, 0), End: (5, 0), Sacrifice: (4, 1)

```
K O L L L L
J J L K O O
K # # # O L
# L O O K K
# # K K O L
# K O L K #
```

### Step 3

Start: (2, 0), End: (2, 5), Sacrifice: (5, 4)

```
K O L L L L
J J L K O O
# # # # # #
# L O O K K
# # K K O L
# K O L # #
```

### Step 4

Start: (4, 3), End: (4, 5), Sacrifice: (0, 2)

```
K O # L L L
J J L K O O
# # # # # #
# L O O K K
# # K # # #
# K O L # #
```

### Step 5

Start: (0, 4), End: (3, 4), Sacrifice: (3, 3)

```
K O # L # L
J J L K # O
# # # # # #
# L O # # K
# # K # # #
# K O L # #
```

### Step 6

Start: (5, 1), End: (5, 3), Sacrifice: (1, 1)

```
K O # L # L
J # L K # O
# # # # # #
# L O # # K
# # K # # #
# # # # # #
```

### Step 7

Start: (1, 2), End: (4, 2), Sacrifice: (1, 3)

```
K O # L # L
J # # # # O
# # # # # #
# L # # # K
# # # # # #
# # # # # #
```

### Step 8

Start: (0, 0), End: (0, 3), Sacrifice: (1, 0)

```
# # # # # L
# # # # # O
# # # # # #
# L # # # K
# # # # # #
# # # # # #
```

### Step 9

Start: (0, 5), End: (3, 5), Sacrifice: (3, 1)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

