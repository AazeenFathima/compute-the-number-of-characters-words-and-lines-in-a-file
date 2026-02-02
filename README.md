# compute-the-number-of-characters-words-and-lines-in-a-file

# Program to count characters, words, and lines in a file

# Open the file in read mode
k = open('D:/a.txt', 'r')

char, wc, lc = 0, 0, 0

for line in k:
    for c in line:
        char += 1
        if c == ' ':
            wc += 1
        if c == '\n':
            wc += 1
            lc += 1

k.close()  # Always good to close the file

print("The number of characters is %d\nThe number of words is %d\nThe number of lines is %d" % (char, wc, lc))

"""
Sample Output (if D:/a.txt contains "Hello world\nPython"):

The number of characters is 18
The number of words is 3
The number of lines is 1
"""
