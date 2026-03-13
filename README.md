# Stack implementation using list
stack = []

# Push operation
def push(page):
    stack.append(page)
    print(page, "visited")

# Pop operation
def pop():
    if len(stack) == 0:
        print("No pages in history")
    else:
        print("Back from", stack.pop())

# Display stack
def display():
    print("Current History:", stack)

# Real-time example
push("Google")
push("YouTube")
push("Wikipedia")

display()

pop()

display()# Data-structure-practical-program-37
