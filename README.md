#include <stdio.h>
5
#define SUBJECTS 5
#define PASS_MARK 35
void inputMarks(int marks[]);
void displayMarks(const int marks[]);
void analyseMarks(const int marks[]);
void inputMarks(int marks[])
{
 int i, value;
 for (i = 0; i < SUBJECTS; i++)
 {
 do
 {
 printf("Enter marks for Subject %d (0-100): ", i + 1);
 if (scanf("%d", &value) != 1)
 {
 printf("Invalid input. Enter an integer.\\n");
 while (getchar() != '\\n')
 ;
 value = -1;
 }
 else if (value < 0 || value > 100)
 {
 printf("Marks must be between 0 and 100.\\n");
 }
 } while (value < 0 || value > 100);
 marks[i] = value;
 }
 printf("Marks entered successfully.\\n");
}
void displayMarks(const int marks[])
{
 int i;
 printf("\\n------ STUDENT MARKS ------\\n");
 for (i = 0; i < SUBJECTS; i++)
 {
 printf("Subject %d : %d\\n", i + 1, marks[i]);
 }
}
void analyseMarks(const int marks[])
{
 int i, total = 0;
 int highest = marks[0];
 int lowest = marks[0];
 int passed = 1;
 float average;
 char grade;
 for (i = 0; i < SUBJECTS; i++)
 {
 total += marks[i];
 if (marks[i] > highest)
 highest = marks[i];
 if (marks[i] < lowest)
 lowest = marks[i];
 if (marks[i] < PASS_MARK)
 passed = 0;
 }6
 average = total / (float)SUBJECTS;
 if (average >= 90)
 grade = 'A';
 else if (average >= 80)
 grade = 'B';
 else if (average >= 70)
 grade = 'C';
 else if (average >= 60)
 grade = 'D';
 else if (average >= 50)
 grade = 'E';
 else
 grade = 'F';
 printf("\\n------ MARKS ANALYSIS ------\\n");
 printf("Total Marks : %d / %d\\n", total, SUBJECTS * 100);
 printf("Average Marks : %.2f\\n", average);
 printf("Highest Mark : %d\\n", highest);
 printf("Lowest Mark : %d\\n", lowest);
 printf("Grade : %c\\n", grade);
 if (passed)
 printf("Result  else
 printf("Result }
int main(void)
{
 int marks[SUBJECTS] = {0};
 int choice;
 int marksEntered = 0;
 do
 {
: PASS\\n");
: FAIL\\n");
 printf("\\n===== STUDENT MARKS ANALYSIS SYSTEM =====\\n");
 printf("1. Enter / Update Marks\\n");
 printf("2. Display Marks\\n");
 printf("3. Analyse Marks\\n");
 printf("4. Exit\\n");
 printf("Enter your choice: ");
 if (scanf("%d", &choice) != 1)
 {
 printf("Invalid input. Enter a menu number.\\n");
 while (getchar() != '\\n')
 ;
 choice = 0;
 }
 switch (choice)
 {
 case 1:
 inputMarks(marks);
 marksEntered = 1;
 break;
 case 2:
 if (marksEntered)
 displayMarks(marks);
 else
 printf("Please enter marks first.\\n");
 break;
 case 3:
 if (marksEntered)
 analyseMarks(marks);
 else7
 printf("Please enter marks first.\\n");
 break;
 case 4:
 printf("Thank you for using the program.\\n");
 break;
 default:
 printf("Invalid choice. Please try again.\\n");
 }
 } while (choice != 4);
 return 0;
}
7. Testing and Results
7.1 Test cases
No. Test input / operation Expected result 