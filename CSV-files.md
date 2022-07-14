# Introduction

As stated in the introduction, there are 2 kinds of csv file in this program: The overview and the individual questions result. 

The overview gives the student a general sensing of how well they did in the paper, while the individual questions are the student's individual feedback on what they have or have not achieved in their submitted work.

This program requires a *very specific format* for these csv files for the program to work properly, as will be explained in this section.

Also, ensure that the names of the student is consistent across the csv files, if not the program will have difficulties matching the data to the student.

# Overview csv file

![image](https://user-images.githubusercontent.com/109229874/178938587-67d68701-de4f-4d14-b59d-5714318ee765.png)

The overview *csv* file must adhere to the format as seen in the example above.

In table form (such as that in excel), it should look like this:

<table>
    <tr><th>Paper name</th><th>Paper1</th><th>Paper2</th><th>Paper3</th><th>...</th><th>E-mail address</th>
    <tr><td>Maximum score</td><td>Max Paper1</td> <td>Max Paper2</td><td>Max Paper3</td><td>...</td><td></td>
    <tr><td>Student1 </td> <td>Paper 1 Score</td><td>Paper 2 Score</td> <td> Paper 3 Score</td><td>...</td><td>E-mail address of Student1</td>
    <tr><td>Student2 </td> <td>Paper 1 Score</td><td>Paper 2 Score</td> <td> Paper 3 Score</td><td>...</td><td>E-mail address of Student2</td>
</table>

After you have gotten the first 3 rows (headers, maxscore, at least 1 studentscore), the following rows are in the following format:

<table>
    <tr><td>Name of Student</td><td>Paper 1 score</td><td>Paper 2 score</td><td>...</td><td>Email address of the student</td></tr>
</table>

You can also add in as many papers and grading points as you want, just add a column *to the left* of the E-mail address column.

# Questions csv file

The individual questions csv is a more detailed look into what the student has coded successfully, as decided by criteria the teacher sets.

![image](https://user-images.githubusercontent.com/109229874/178943326-09cc97e2-c953-4926-baef-9a5ca1058226.png)

Above is an example of how the individual question's csv will look like

More generally, the format for the questions file will be as below

<table>
    <tr><th>Question number/name</th><th>Criteria 1</th><th>Criteria 2</th>Criteria 3</th><th>Criteria 4</th><th>...</th></tr>
    <tr><td>Student 1 name</td><td>1 0</td><td>1/0</td><td>1/0</td><td>...</td>
</table>

Do note that the current implementation of the code only allows for *1s or 0s* to be put into each individual cell, with 1 meaning "Achieved" and 0 meaning "Not achieved"

If you have any criteria that requires more than a 1 or 0, consider splitting the criteria into different components. An example would be the "Style points" field above, which has been split into "Style points 1", "Style points 2" and "Style points 3".

This program supports more than 1 question file, depending on how many questions you have. [Just make the corresponding edit to the code.](https://github.com/Nathan-Sivali-Sudikarman/Computing-Grade-distributor/wiki/Edits-to-the-code#the-individual-question-files)