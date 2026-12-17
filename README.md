Ex-09- Event Registration using Figma

AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

CODE:
~~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tech Fest 2026</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #eef4ff;
            color: #222;
            line-height: 1.5;
            margin: 0;
        }

        header, footer {
            background-color: #123c75;
            color: white;
            text-align: center;
        }

        header {
            padding: 30px 16px;
        }

        header h1 {
            margin: 0 0 8px;
        }

        header p, footer p {
            margin: 0;
        }

        nav {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px 24px;
            background-color: #222;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
        }

        nav a:hover, nav a:focus-visible {
            text-decoration: underline;
        }

        .event {
            max-width: 720px;
            margin: 0 auto;
            text-align: center;
            padding: 25px 16px;
        }

        .event h2 {
            color: #123c75;
            margin: 0 0 12px;
        }

        .event p {
            margin: 0;
        }

        .form {
            background-color: white;
            width: 100%;
            max-width: 450px;
            margin: 0 auto;
            padding: 25px;
            text-align: left;
            border-radius: 10px;
            box-shadow: 0 0 10px rgb(0 0 0 / 18%);
        }

        label {
            display: block;
            margin: 0 0 4px;
            font-weight: bold;
        }

        input, select, button {
            width: 100%;
            font: inherit;
            border-radius: 5px;
        }

        input, select {
            padding: 10px;
            margin: 0 0 16px;
            border: 1px solid #767676;
            background-color: white;
            color: #222;
        }

        button {
            background-color: #123c75;
            color: white;
            padding: 12px;
            border: none;
            cursor: pointer;
        }

        button:enabled:hover {
            background-color: green;
        }

        button:disabled {
            background-color: #5c6778;
            cursor: not-allowed;
        }

        .form .form-note {
            margin: 0 0 12px;
            color: #454c57;
            font-size: 0.9rem;
        }

        footer {
            padding: 15px;
            margin-top: 30px;
        }
    </style>
</head>

<body>
    <header>
        <h1>TECH FEST 2026</h1>
        <p>Explore Technology and Innovation</p>
    </header>

    <nav aria-label="Main navigation">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#register">Register</a>
        <a href="#contact">Contact</a>
    </nav>

    <main>
        <section class="event" id="home">
            <h2>Welcome to Tech Fest</h2>
            <p>Explore new ideas and meet people who share your curiosity about technology.</p>
        </section>

        <section class="event" id="about">
            <h2>About Tech Fest</h2>
            <p>Tech Fest brings together technology enthusiasts to share projects,
                exchange ideas, and learn from one another.</p>
        </section>

        <section class="event" id="register">
            <h2 id="register-title">Register for Tech Fest</h2>

            <!-- Set action to your registration endpoint before enabling submission. -->
            <form class="form" method="post"
                  aria-labelledby="register-title" aria-describedby="form-note">
                <label for="full-name">Full name</label>
                <input id="full-name" name="fullName" type="text"
                       autocomplete="name" required>

                <label for="email">Email address</label>
                <input id="email" name="email" type="email"
                       autocomplete="email" required>

                <label for="interest">Area of interest</label>
                <select id="interest" name="interest" required>
                    <option value="" disabled selected>Choose an area of interest</option>
                    <option value="web-development">Web development</option>
                    <option value="robotics">Robotics</option>
                    <option value="ai">Artificial intelligence</option>
                    <option value="other">Other</option>
                </select>

                <p class="form-note" id="form-note">
                    This is a preview. Registration submissions are not enabled.
                </p>
                <button type="submit" disabled>Register</button>
            </form>
        </section>

        <section class="event" id="contact">
            <h2>Contact</h2>
            <p>Questions? Email the organizers at
                <a href="mailto:techfest@example.org">techfest@example.org</a>.
            </p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Tech Fest</p>
    </footer>
</body>
</html>


~~~~

OUTPUT:
<img width="1912" height="915" alt="Screenshot 2026-12-17 232913" src="https://github.com/user-attachments/assets/789e1329-5cd2-4389-a0bd-dfb1e77457d8" />


RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
