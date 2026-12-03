# Ex04 Time Table

# Date:4/12/2026

# AIM

To write a html webpage page to display your slot timetable.

# ALGORITHM

## STEP 1

Create a Django-admin Interface.

## STEP 2

Create a static folder and inert HTML code.

## STEP 3

Create a simple table using `<table>` tag in html.

## STEP 4

Add header row using `<th>` tag.

## STEP 5

Add your timetable using `<td>` tag.

## STEP 6

Execute the program using runserver command.

# PROGRAM

time.html

```
<!doctype html>
<html>
  <head>
    <title>Saveetha Slot Time Table</title>

    <style>
      body {
        background: black;
        font-family: "Times New Roman", serif;
        padding: 30px;
      }

      .container {
        width: 780px;
        margin: auto;
        background: white;
        padding: 15px;
      }

      /* College Header */
      .college-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        color: #064b91;
        border-bottom: 3px solid #064b91;
        padding: 10px;
      }

      .college-name {
        font-family: Arial;
        font-size: 30px;
        font-weight: bold;
      }

      .autonomous {
        background: orangered;
        color: white;
        padding: 5px;
        font-size: 18px;
      }

      .tnea {
        background: #064b91;
        color: white;
        padding: 10px;
        text-align: center;
        font-family: Arial;
        font-size: 18px;
      }

      .approved {
        color: #064b91;
        font-family: Arial;
        font-size: 14px;
      }

      /* Tables */
      h3 {
        text-align: center;
        margin: 20px 0 10px;
      }

      table {
        width: 100%;
        border-collapse: collapse;
        text-align: center;
        margin-bottom: 20px;
      }

      th,
      td {
        border: 2px solid #168ca4;
        padding: 12px 5px;
        font-size: 16px;
      }

      th {
        background: #f4dc20;
      }

      .time {
        background: #f4dc20;
        font-weight: bold;
      }

      .slot {
        background: #26bfd2;
        font-weight: bold;
        color: #064765;
      }

      .subjects th {
        background: #eeeeee;
        border: 1px solid #999;
      }

      .subjects td {
        border: 1px solid #999;
        background: white;
        padding: 10px;
        font-size: 15px;
      }
    </style>
  </head>

  <body>
    <div class="container">
      <!-- FIRST: COLLEGE HEADER -->

      <div class="college-header">
        <div>
          <div class="college-name">
            SAVEETHA
            <span class="autonomous">AUTONOMOUS</span>
            <br />
            ENGINEERING COLLEGE
          </div>

          <div class="approved">
            Approved by AICTE | Affiliated to Anna University
          </div>
        </div>

        <div class="tnea">
          TNEA CODE
          <h1 style="margin: 5px">1216</h1>
        </div>
      </div>

      <!-- SECOND: SLOT TIME TABLE -->

      <h3>SLOT TIME TABLE - LOKESH C (26018290)</h3>

      <table>
        <tr>
          <th>Day/Time</th>
          <th>Monday</th>
          <th>Tuesday</th>
          <th>Wednesday</th>
          <th>Thursday</th>
          <th>Friday</th>
          <th>saturday</th>
        </tr>

        <tr>
          <td class="time">8-9:30</td>
          <td class="slot">WEB</td>
          <td class="slot">WEB</td>
          <td class="slot">DIGITAL</td>
          <td class="slot">PYTHON</td>
          <td class="slot">PYTHON</td>
          <td class="slot">CA</td>
        </tr>

        <tr>
          <td class="time">9:45-11:15</td>
          <td class="slot">PYTHON</td>
          <td class="slot">CAREER</td>
          <td class="slot">FREE</td>
          <td class="slot">CA</td>
          <td class="slot">FREE</td>
          <td class="slot">EDM</td>
        </tr>

        <tr>
          <td class="time">11:45-1:15</td>
          <td class="slot" colspan="6">L U N C H</td>
        </tr>

        <tr>
          <td class="time">1:15-3</td>
          <td class="slot">FREE</td>
          <td class="slot">DIGITAL</td>
          <td class="slot">FREE</td>
          <td class="slot">FREE</td>
          <td class="slot">FREE</td>
          <td class="slot">WEB</td>
        </tr>

        <tr>
          <td class="time">3-4:30</td>
          <td class="slot">FREE</td>
          <td class="slot">EDM</td>
          <td class="slot">FREE</td>
          <td class="slot">FREE</td>
          <td class="slot">EEE</td>
          <td class="slot">FREE</td>
        </tr>
      </table>

      <!-- THIRD: SUBJECT DETAILS -->

      <table class="subjects">
        <tr>
          <th>S. No.</th>
          <th>Subject Code</th>
          <th>Subject Name</th>
        </tr>

        <tr>
          <td>1.</td>
          <td>19AI414</td>
          <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
          <td>2.</td>
          <td>19EE404</td>
          <td>DIGITAL ELECTRONICS</td>
        </tr>

        <tr>
          <td>3.</td>
          <td>19AI301</td>
          <td>PYTHON</td>
        </tr>

        <tr>
          <td>4.</td>
          <td>19CS305</td>
          <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
          <td>5.</td>
          <td>19EY708</td>
          <td>CAREER DEVOLPMENT</td>
        </tr>

        <tr>
          <td>6.</td>
          <td>19AI302</td>
          <td>ENGINEERING DESIGN AND MODELING</td>
        </tr>

        <tr>
          <td>6.</td>
          <td>19EE305</td>
          <td>EEE</td>
        </tr>
      </table>
    </div>
  </body>
</html>

```

# OUTPUT

![alt text](<Screenshot 2026-12-03 094245.png>)

# RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.
