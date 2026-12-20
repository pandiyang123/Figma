# Ex09 Event Registration Web Application
## Date:09.12.2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea, #764ba2);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            width: 100%;
            max-width: 500px;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        h1 {
            text-align: center;
            color: #563d9b;
            margin-bottom: 10px;
        }

        p {
            text-align: center;
            color: #666;
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin-bottom: 7px;
            font-weight: bold;
            color: #333;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            margin-bottom: 18px;
            border: 1px solid #ccc;
            border-radius: 7px;
            font-size: 15px;
        }

        textarea {
            resize: vertical;
        }

        button {
            width: 100%;
            padding: 13px;
            background: #563d9b;
            color: white;
            border: none;
            border-radius: 7px;
            font-size: 17px;
            cursor: pointer;
        }

        button:hover {
            background: #38246f;
        }

        footer {
            text-align: center;
            margin-top: 20px;
            color: #777;
            font-size: 13px;
        }
    </style>
</head>

<body>

    <div class="container">

        <h1>Event Registration</h1>
        <p>Register now and be a part of our exciting event!</p>

        <form onsubmit="registerEvent(event)">

            <label for="name">Full Name</label>
            <input type="text" id="name"
                   placeholder="Enter your full name" required>

            <label for="email">Email Address</label>
            <input type="email" id="email"
                   placeholder="Enter your email" required>

            <label for="phone">Phone Number</label>
            <input type="tel" id="phone"
                   placeholder="Enter your phone number"
                   pattern="[0-9]{10}" required>

            <label for="college">College Name</label>
            <input type="text" id="college"
                   placeholder="Enter your college name" required>

            <label for="event">Select Event</label>
            <select id="event" required>
                <option value="">Choose an event</option>
                <option value="Web Development Workshop">Web Development Workshop</option>
                <option value="Coding Competition">Coding Competition</option>
                <option value="AI Seminar">AI Seminar</option>
                <option value="Technical Quiz">Technical Quiz</option>
            </select>

            <label for="date">Event Date</label>
            <input type="date" id="date" required>
            <button type="submit">Register Now</button>
            
           
        </form>

        <footer>
            &copy; 2026 Event Registration. All Rights Reserved.
        </footer>

    </div>

    <script>
        function registerEvent(event) {
            event.preventDefault();

            let name = document.getElementById("name").value;

            alert("Registration Successful! Thank you, " + name);

            event.target.reset();
        }
    </script>

</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="740109212-09348646-f30c-45a9-bd2e-5a9a05f56d68" src="https://github.com/user-attachments/assets/48931018-d1c3-4577-8814-153c3b53b74d" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
