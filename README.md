# Quiz App

A responsive quiz application where users can select topics, answer multiple-choice questions, and view their scores.

## Features
- Topic selection (General Knowledge, History, Science, Sports)
- Questions fetched from OpenTDB API
- One question at a time display
- Score tracking with final results
- Responsive design using Tailwind CSS

## Technologies Used
- HTML5
- Tailwind CSS (via CDN)
- JavaScript (ES6+)
- OpenTDB API

## Project Structure
quiz-app/
├── index.html # Home / Topic Selection Page
├── quiz.html # Quiz Page
├── score.html # Score Page
├── README.md # Project documentation
├── .gitignore # Ignore unnecessary files
├── assets/
│ ├── css/
│ │ └── styles.css # Custom CSS
│ ├── js/
│ │ ├── app.js # Main application logic
│ │ ├── quiz.js # Quiz functionality
│ │ └── api.js # API handling
│ └── images/ # Assets and icons

text

## How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/mejpg37/Quiz-App.git
Open index.html in your web browser

No server required - runs directly in browser

API Reference
This app uses the Open Trivia Database API

Endpoint: https://opentdb.com/api.php?amount=10&category={id}&type=multiple

Author
Mohammed Hussen - ALX Africa Student

License
This project is open source and available under the MIT License.