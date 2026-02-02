# program-92
import math

# Input from user
num = int(input("Enter an integer: "))

# Handle numbers less than 2
if num <= 1:
    print(num, "is not a prime number")
else:
    isprime = True  # Assume num is prime

    # Check divisibility from 2 to sqrt(num)
    for i in range(2, int(math.sqrt(num)) + 1):
        if num % i == 0:
            isprime = False
            break

    # Output result
    if isprime:
        print(num, "is a prime number")
    else:
        print(num, "is not a prime number")
output
Enter an integer: 17
17 is a prime number
Enter an integer: 20
20 is not a prime number
