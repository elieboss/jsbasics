# jsbasics
jsbasics


Description:
High schools of different sizes are divided into different regions, and each region has a unique annual conference date. Here’s how the regions are divided:

Region	# of Students	Conference Date
X	under 300	2/15
Y	between 300 and 800	5/10
Z	more than 800	8/25

Task:

User Input: Use window.prompt to ask the user for the number of students in their high school.

Input Validation: If the input is not a number, display an error message.

Region and Date Determination: Based on the number of students, determine the region and the conference date.

Display the Results: Show a message that includes the number of students, the region, and the conference date with the weekday.

Future Dates: Also display the conference dates for the next three years.

Example Code Walkthrough:

Prompting the User:

let studentStr = window.prompt("Enter the number of students in your high school:", "");


Explanation: Similar to the previous example, this line asks the user for input and stores it as a string.

Converting the Input:

let students = parseInt(studentStr);


Explanation: Converts the string input into an integer. If the user enters something non-numeric, students will be NaN.

Validation:

if (isNaN(students)) {
  document.write("Invalid input. Please reload and enter a number.");
}


Explanation: Checks if the input is not a number and displays an error message if so.

Determining the Region and Conference Date:

let region;
let month;
let day;

if (students < 300) {
  region = "X";
  month = 2;
  day = 15;
} else if (students <= 800) {
  region = "Y";
  month = 5;
  day = 10;
} else {
  region = "Z";
  month = 8;
  day = 25;
}


Explanation: This segment checks the number of students and assigns the corresponding region and conference date. For example, fewer than 300 students get Region X and a conference date of February 15, and so on.

Calculating the Weekday:

let today = new Date();
let thisYear = today.getFullYear();

let weekDays = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];

let confDateStr = month + "/" + day + "/" + thisYear;
let confDate = new Date(confDateStr);
let wkNum = confDate.getDay();
let wkName = weekDays[wkNum];


Explanation: These lines create the full date for the conference, determine the weekday, and convert the weekday number into a readable name.

Displaying Results:

document.write(`With ${students} students, your school

“Enjoy.”
00:00

Absolutely, let’s continue and wrap it up!

6) Displaying the Results (continued):
document.write(`With ${students} students, your school belongs to Region ${region}. Your conference is scheduled on ${month}/${day}/${thisYear} (${wkName}).`);


Explanation: This line prints a message that shows the number of students, the determined region, and the conference date along with the weekday name. For example, if there are 450 students, it might say: “With 450 students, your school belongs to Region Y. Your conference is scheduled on 5/10/2026 (Monday).”

7) Displaying the Next Three Years of Conference Dates:
document.write("<ul>");
for (let y = thisYear; y <= thisYear + 2; y++) {
  let futureConfDateStr = month + "/" + day + "/" + y;
  let futureConfDate = new Date(futureConfDateStr);

  let futureWkNum = futureConfDate.getDay();
  let futureWkName = weekDays[futureWkNum];

  document.write(`<li>${futureConfDateStr} (${futureWkName}).</li>`);
}
document.write("</ul>");


Explanation: This part loops through the current year and the next two years, creating and displaying the conference dates for each of those years. Each date is shown as a bullet point in the list, with the correct weekday name. This way, the user gets a complete overview of the upcoming conference dates for the next three years.

And that’s the complete walkthrough of the new example! Each step mirrors the original problem but with different values and a different context. If you have any further questions or need more examples, just let me know!