# word-puzzle-solver
This program builds a word-finder game using a word ladder. It applies BFS to transform **SORT** into **KIND** by changing one letter at a time, hides the resulting words in a 10×10 grid, and lets the user find and enter them before displaying the final score.
from collections import deque

DICTIONARY = {
    "SORT", "SORD", "FORD", "FOND", "FIND", "KIND"
}

GRID_SIZE = 10

def is_one_letter_diff(w1, w2):
    return sum(a != b for a, b in zip(w1, w2)) == 1

def find_word_ladder(start, end):
    if start not in DICTIONARY or end not in DICTIONARY:
        return []
    queue = deque([[start]])
    visited = set([start])
    while queue:
        path = queue.popleft()
        last = path[-1]
        if last == end:
            return path
        for word in DICTIONARY:
            if word not in visited and is_one_letter_diff(last, word):
                visited.add(word)
                queue.append(path + [word])
    return []

def create_empty_grid(size):
    from random import choice
    import string
    # Fill with random letters
    return [[choice(string.ascii_uppercase) for _ in range(size)] for _ in range(size)]

def place_word(grid, word, row, col, direction):
    if direction == "horizontal":
        for i, ch in enumerate(word):
            grid[row][col + i] = ch
    elif direction == "vertical":
        for i, ch in enumerate(word):
            grid[row + i][col] = ch
    elif direction == "diagonal":
        for i, ch in enumerate(word):
            grid[row + i][col + i] = ch

def print_grid(grid):
    for row in grid:
        print(" ".join(row))

def play_word_finder(grid, hidden_words):
    print("\nFind and type the hidden words you see in the grid.")
    print(f"There are {len(hidden_words)} words.")
    found = set()

    for _ in range(len(hidden_words) + 2):
        guess = input("Enter a word (or press Enter to finish): ").strip().upper()
        if not guess:
            break
        if guess in hidden_words and guess not in found:
            print("Correct!")
            found.add(guess)
        elif guess in found:
            print("Already found.")
        else:
            print("Incorrect or not in the puzzle.")

    print("\nResults:")
    print(f"You found {len(found)} out of {len(hidden_words)} words.")
    print("Words found:", ", ".join(found))
    print("Words missed:", ", ".join(hidden_words - found))

def main():
    start = "SORT"
    end = "KIND"
    path = find_word_ladder(start, end)
    if not path:
        print("No path found.")
        return

    directions = ["horizontal", "vertical", "diagonal"]
    grid = create_empty_grid(GRID_SIZE)
    word_directions = {}
    row, col = 0, 0

    for i, word in enumerate(path):
        direction = directions[i % 3]
        word_directions[word] = direction
        place_word(grid, word, row, col, direction)

        # Update next placement position
        if direction == "horizontal":
            row += 2
        elif direction == "vertical":
            col += 2
        elif direction == "diagonal":
            row += 2
            col += 2

    print("\nWORD FINDER PUZZLE:\n")
    print_grid(grid)

    play_word_finder(grid, set(path))

if _name_ == "_main_":
    main()
