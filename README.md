# Ex02 Time Table
## Date: 07-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder under the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

slot.html

```
<head>
<body>
        <title>Time Table</title>
        <link rel="stylesheet" href="slot.css">
</head>
<body>
    <img class="img" src="logo.png">
    
    <table class="tabletime" align="center" border="1" cellspacing="2" cellpadding="4">
      <caption align="center"><b>SLOT TIME TABLE - Alvina Sha - 26013515</b></caption>

    <tr bgcolor="#1e293b" style="color: #ffffff;" align="center">
        <th>Day/Time</th>
        <th>8:00 - 9:30</th>
        <th>9:45 - 11:15</th>
        <th>11:15 - 12:15</th>
        <th>12:15 - 1:15</th>
        <th>1:15 - 2:45</th>
        <th>3:00 - 4:30</th>
    </tr>

    <tr align="center">
        <td bgcolor="#1e293b" style="color: #ffffff;"><b>Monday</b></td>
        <td>FOC</td>
        <td>PYTHON</td>
        <td class="free-slot">FREE SLOT</td>
        <td>LUNCH BREAK</td>
        <td class="free-slot">FREE SLOT</td>
        <td>FWAD</td>
    </tr>

    <tr align="center">
        <td bgcolor="#1e293b" style="color: #ffffff;"><b>Tuesday</b></td>
        <td class="free-slot">FREE SLOT</td>
        <td>MATH</td>
        <td>MM</td>
        <td>LUNCH BREAK</td>
        <td>MATH</td>
        <td class="free-slot">FREE SLOT</td>    
    </tr>

    <tr align="center">
        <td bgcolor="#1e293b" style="color: #ffffff;"><b>Wednesday</b></td>
        <td>FWAD</td>
        <td class="free-slot">FREE SLOT</td>
        <td>MM</td>
        <td>LUNCH BREAK</td>
        <td class="free-slot">FREE SLOT</td>
        <td>CA</td>    
    </tr>

    <tr align="center">
        <td bgcolor="#1e293b" style="color: #ffffff;"><b>Thursday</b></td>
        <td>PYTHON</td>
        <td>FOC</td>
        <td>MM</td>
        <td>LUNCH BREAK</td>
        <td class="free-slot">FREE SLOT</td>
        <td>BEEE</td>
    </tr>

    <tr align="center">
        <td bgcolor="#1e293b" style="color: #ffffff;"><b>Friday</b></td>
        <td>FWAD</td>
        <td class="free-slot">FREE SLOT</td>
        <td>MM</td>
        <td>LUNCH BREAK</td>
        <td class="free-slot">FREE SLOT</td>
        <td>CA</td>
    </tr>

    <tr align="center">
        <td bgcolor="#1e293b" style="color: #ffffff;"><b>Saturday</b></td>
        <td>PYTHON</td>
        <td>CDS</td>
        <td class="free-slot">FREE SLOT</td>
        <td>LUNCH BREAK</td>
        <td class="free-slot">FREE SLOT</td>
        <td class="free-slot">FREE SLOT</td>
    </tr>
    </table>

    <br><br>

    <table class="course" align="center" border="1" cellspacing="2" cellpadding="4">
    <tr bgcolor="#1e293b" style="color: #ffffff;">
        <th>S.No</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>
    <tr align="center">
        <td>1.</td>
        <td>19AI301</td>
        <td>Python Programming (PYTHON)</td>
    </tr>
    <tr align="center">
        <td>2.</td>
        <td>19AI414</td>
        <td>Fundamentals of Web Application Development (FWAD)</td>
    </tr>
    <tr align="center">
        <td>3.</td>
        <td>19MA201</td>
        <td>Calculus and Matrix Algebra (MATH)</td>
    </tr>
    <tr align="center">
        <td>4.</td>
        <td>19CS305</td>
        <td>Computer Architecture (CA)</td>
    </tr>
    <tr align="center">
        <td>5.</td>
        <td>19EE305</td>
        <td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td>
    </tr>
    <tr align="center">
        <td>6.</td>
        <td>19CS412</td>
        <td>Fundamentals of Cryptocurrency (FOC)</td>
    </tr>
    <tr align="center">
        <td>7.</td>
        <td>19EY701</td>
        <td>Career Development Skills (CDS)</td>
    </tr>
    <tr align="center">
        <td>8.</td>
        <td>-</td>
        <td>Mentor Meet (MM)</td>
    </tr>
    </table>
</body>
</html>
```

slot.css

```
body {
    background-color: #f8fafc;
    font-family: Arial, sans-serif;
}

.img {
    display: block;
    width: 50%;
    margin: 20px auto;
}

.tabletime {
    background-color: #ffffff;
    border-collapse: collapse;
    margin-top: 20px;
}

.tabletime caption {
    font-size: 20px;
    margin-bottom: 10px;
    color: #1e293b;
}

.tabletime tr th,
.tabletime tr td {
    width: 145px;
    height: 36px;
    border: 1px solid #94a3b8;
}

.free-slot {
    background-color: #e8f3ee;
    color: #2f5e4e;
    font-weight: bold;
}

.course {
    background-color: #ffffff;
    border-collapse: collapse;
}

.course tr th {
    height: 32px;
    border: 1px solid #94a3b8;
}

.course tr td {
    height: 30px;
    border: 1px solid #94a3b8;
}

.course tr td:nth-child(1) {
    width: 100px;
}

.course tr td:nth-child(2) {
    width: 220px;
}

.course tr td:nth-child(3) {
    width: 380px;
}
```


## OUTPUT

Webpage:

![alt text](image-1.png)

Server Side:

![alt text](image-2.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
