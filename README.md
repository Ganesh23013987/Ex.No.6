# Ex.No.6 – AI-Assisted Programming and Debugging

## Aim

To write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with multiple AI tools.

## AI Tools Required

- ChatGPT
- Google Gemini
- GitHub Copilot
- Python 3.x
- Visual Studio Code

## Explanation

AI-assisted programming helps developers write, debug, and optimize programs using Artificial Intelligence tools. In this experiment, the Persona Pattern is used by assigning the role of an experienced Python programmer to different AI tools.

The selected application is a Student Performance Analyzer. It calculates the average mark, identifies the student's grade, and displays the result.

The same programming task is given to multiple AI tools such as ChatGPT and Google Gemini. Their generated code is compared based on code quality, correctness, readability, and execution efficiency.

## Procedure

1. Select a programming problem related to Student Performance Analysis.
2. Assign the persona of an experienced programmer to multiple AI tools.
3. Generate Python code using ChatGPT and Google Gemini.
4. Compare the generated code and outputs.
5. Execute the programs and identify possible bugs.
6. Optimize the code for better performance.
7. Analyze the time and space complexity.
8. Generate unit test cases.
9. Compare manual coding with AI-assisted coding.
10. Analyze the overall code quality.

## Prompt Used

### ChatGPT Prompt

Act as an experienced Python programmer. Develop a Student Performance Analyzer that accepts a student's name and marks, calculates the average, assigns a grade, and displays the performance report. Write clean and efficient Python code.

### Google Gemini Prompt

Act as a professional Python developer. Create a Student Performance Analyzer program. Include input validation, average calculation, grade assignment, and output display. Identify bugs, optimize the code, explain complexity, and generate unit test cases.

## Program
'''py

    # Student Performance Analyzer

    def analyze_performance(name, marks):
        if not marks:
            return "No marks available"

        average = sum(marks) / len(marks)

        if average >= 90:
            grade = "A+"
        elif average >= 80:
            grade = "A"
        elif average >= 70:
            grade = "B"
        elif average >= 60:
            grade = "C"
        else:
            grade = "D"

        print("\nStudent Performance Report")
        print("--------------------------")
        print("Name:", name)
        print("Marks:", marks)
        print("Average:", round(average, 2))
        print("Grade:", grade)


    name = input("Enter student name: ")

    marks = list(map(int, input(
        "Enter marks separated by spaces: "
    ).split()))

    analyze_performance(name, marks)
'''

## Sample Output

    Enter student name: Loga
    Enter marks separated by spaces: 85 90 80 95 90

    Student Performance Report
    --------------------------
    Name: Loga
    Marks: [85, 90, 80, 95, 90]
    Average: 88.0
    Grade: A

## Bug Identification and Optimization

- Checked whether the marks list is empty.
- Used a separate function to improve code reusability.
- Used conditional statements to assign grades correctly.
- Used built-in functions such as sum() and len().
- Rounded the average to two decimal places.
- Improved code readability and maintainability.

## Time and Space Complexity

**Time Complexity: O(n)**

The program calculates the total marks and average by processing all the elements in the list. Therefore, the time complexity is O(n).

**Space Complexity: O(n)**

The marks are stored in a list. Therefore, the space complexity is O(n).

## Unit Testing

| Test Case | Input | Expected Output |
|-----------|-------|-----------------|
| 1 | [90, 95, 85] | A+ |
| 2 | [80, 85, 75] | A |
| 3 | [70, 75, 72] | B |
| 4 | [60, 65, 62] | C |
| 5 | [45, 50, 55] | D |
| 6 | [] | No marks available |

## Comparison of AI Tools

| Criteria | ChatGPT | Google Gemini |
|----------|---------|---------------|
| Code Generation | Generates Python code | Generates Python code |
| Readability | Easy to understand | Easy to understand |
| Debugging | Identifies coding errors | Suggests error corrections |
| Optimization | Suggests improvements | Suggests improvements |
| Unit Testing | Generates test cases | Generates test cases |

## Manual Coding vs AI-Assisted Coding

| Manual Coding | AI-Assisted Coding |
|---------------|--------------------|
| Requires more time | Saves development time |
| Errors are identified manually | AI helps identify errors |
| Optimization is done manually | AI suggests improvements |
| Test cases are written manually | AI generates test cases |
| Requires programming experience | Helps beginners understand code |

## Code Quality Analysis

The generated program was analyzed based on correctness, readability, reusability, efficiency, and maintainability.

The program uses functions and conditional statements to make the code simple and understandable. AI tools helped in generating the program, identifying possible errors, suggesting improvements, and creating test cases.

## Conclusion

AI-assisted programming helps developers reduce coding time, identify bugs, improve code quality, and generate test cases. Comparing multiple AI tools helps understand their advantages in software development.

## Result

Thus, the Student Performance Analyzer was successfully implemented using Python with the assistance of multiple AI tools. The generated code was tested, optimized, and analyzed successfully.
