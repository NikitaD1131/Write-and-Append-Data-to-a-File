# Write-and-Append-Data-to-a-File
Python program to write, append, and read data from a file using file handling operations.
# Take input and write to file
text = input("Enter a text to write in the file: ")
file = open("output.txt", "wt")
file.write(text)
file.close()

print("Data successfully written to output.txt.")

# Append additional data
additional_text = input("Enter additional text to append: ")
file = open("output.txt", "at")
file.write("\n"+ additional_text)
file.close()

print("Data successfully appended.")

# Read and display final data

file = open("output.txt", "rt")
content = file.read()
file.close()

print("\nFinal content of output.txt: ")
print(content)
