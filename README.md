# Assignment-no.3


a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a > b and a > c:
    print("Greatest number is:", a)
elif b > c:
    print("Greatest number is:", b)
else:
    print("Greatest number is:", c)

num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even number")
else:
    print("Odd number")

ch = input("Enter a character: ")

if ch >= 'A' and ch <= 'Z':
    print("Uppercase alphabet")
elif ch >= 'a' and ch <= 'z':
    print("Lowercase alphabet")
else:
    print("Not an alphabet")

x = input("Enter anything: ")

if x.isdigit():
    print("It is a number")
else:
    print("It is a character")


output 

Enter first number: 12
Enter second number: 45
Enter third number: 30
Greatest number is: 45.0

Enter a number: 7
Number is Odd

Enter a character: G
Character is Uppercase

Enter any input: 9
Input is a Number