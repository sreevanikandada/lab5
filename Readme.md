# Hello World Django App Setup Guide

   This README outlines the steps to set up and run a basic Django app that returns a "Hello World" JSON message.

   ## Requirements
   - Python 3.x
   - Django (Install via pip)
   - Git

   ## Installation
   1. Clone the repository and navigate to the directory:
      ```bash
      git clone https://github.com/sreevanikandada/lab5
      cd lab5
      ```
   2. Install Django if not already installed:
      ```bash
      pip install django
      ```
   3. Apply database migrations:
      ```bash
      python manage.py migrate
      ```
   4. Start the server to run the app:
      ```bash
      python manage.py runserver
      ```
   5. Open a web browser and view the app at `http://127.0.0.1:8000/`.