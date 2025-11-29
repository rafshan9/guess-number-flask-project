# Higher Lower Game (Flask)

A simple web-based number guessing game built with Python and Flask. The server generates a random number between 0 and 9, and the user guesses the number by modifying the URL.

## Features
- **Random Number Generation**: A new number is picked every time the server restarts.
- **Dynamic Routing**: Uses Flask URL variables to capture user guesses.
- **Visual Feedback**: different GIFs and styled text appear based on whether your guess is too high, too low, or correct.

## Prerequisites
You need to have Python installed.

## Installation

1. Clone or download this repository.
2. Open your terminal in the project folder.
3. Install Flask (if you haven't already):
   ```bash
   pip install flask

1. Run the application:

Bash

python server.py
(Or if using the Flask CLI: py -m flask --app server run)

You should see output indicating the server is running (usually at http://127.0.0.1:5000).

2. How to Play
Open your web browser and go to: http://127.0.0.1:5000/ to see the homepage.

To make a guess, add a slash and a number to the end of the URL.

Examples:

To guess 5: http://127.0.0.1:5000/5

To guess 2: http://127.0.0.1:5000/2

To guess 9: http://127.0.0.1:5000/9

The page will reload and tell you if your guess is too high, too low, or correct!

3. Technologies Used
Python

Flask

HTML/CSS (Inline styles)