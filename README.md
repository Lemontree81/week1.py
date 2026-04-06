################################################################################
#
# Course: F23 - CS 009B
# Assignment: Week 1 Lab
# Name: Tiger Jiang
# NetID: tjian039
#
# Academic Integrity Statement: By submitting this assignment, I affirm that
# this assignment represents my own original work (unless properly cited),
# without the use of unauthorized aids.
# I understand that there will no tolerance towards academic dishonesty,
# and that cheating can and will lead to automatic failure from the class
# as well as a report to the Academic Integrity Committee.
#
################################################################################
def max_magnitude(a, b, c):

    if abs(a) >= abs(b) and abs(a) >= abs(c):
        return a
    elif abs(b) >= abs(c) and abs(b) >= abs(a):
        return b
    elif abs(c) >= abs(a) and abs(c) >= abs(b):
        return c

def main():
    a = int(input("Enter your first number: "))
    b = int(input("Enter your second number: "))
    c = int(input("Enter your third number: "))

    max_magnitude(a, b, c)
    return 0
main()


def draw_triangle(width):
    spaces = 9 - (width - 1) // 2

    print(' ' * spaces + '*' * width)

    if width == 1:
        return
    draw_triangle(width - 2)
pass

def build_dictionary(words):
    d = {}
    for word in words:
        d[word] = d.get(word, 0) + 1
    return d

user_input = input()
words = user_input.split()


d = build_dictionary(words)

for key in sorted(d):
    print(key, "-", d[key])


def normalize(numbers):
    largest = max(numbers)
    result = []
    for num in numbers:
        result.append(f"{num / largest:.2f}")
    print(" ".join(result))

nums = [float(x) for x in input().split()]
normalize(nums)
