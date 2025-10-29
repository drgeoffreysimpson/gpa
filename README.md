# Weighted GPA Calculation Program

The task of this assignment is to create a program that:

1. Allows a user to enter as many course letter grades (A, B, C, D, F) with course hour values as they would like.
2. Calculates the GPA based on those letter grades and hours.

How to Calculate GPA
1. For each course, multiply credits by grade points
2. Add those results to get total quality points
3. Divide total quality points by total number of credits for courses where you earned a letter grade

(We are using a standard 4.0 scale for this calculation)

For example:  
```shell
admin@computer$  gpa_calculation
Enter a letter grade and hours for a course: A 3
Enter a letter grade and hours for a course: B 2
Enter a letter grade and hours for a course: B 3
Enter a letter grade and hours for a course: A 3
Enter a letter grade and hours for a course: 
Your GPA is 3.550!
```

## Detailed Program Specifications:

- Instructions to the user should be clear
- Allows the user to enter as many letter grades and hour combinations as they wish
  - Account for uppercase and lowercase letters
- Properly calculate GPA average based on course letter grades, course hours,  and number of courses
- Display the GPA average to the user with **exactly 3** decimal places
- Code should be well-formatted and properly commented
- Your code comments should explain what your code is doing
- The code must be void of any syntax errors and should run.

## Hints:

- You will need to use at least one looping structure
- Run your code often to catch bugs early. **Iterative development** is a must!

## Think you are finished? Ask yourself these questions:

- [ ] Does my code run?
- [ ] Does my program satisfy the requirements listed above?
- [ ] If I run the program with an A 3, B 3, and C 3, is the GPA 3.0? Is an A with 3 credit hours and a B with 2 credit hours GPA average calculated to 3.600?
- [ ] Did I account for abnormal user input? (or rather, will my program break if someone enters "}[v'34243inm" as a grade and course hours?)
- [ ] Am I using a while loop? (if not, it is likely the program does not satisfy the above requirements)
