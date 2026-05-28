# WEB102 Lab 7 – *Bet*

Submitted by: **Yumin Jang**  
Z Number: **Z23655899**

**Bet** is a full-stack web application built with React and Supabase where users can create and share fun or daring challenges. Each challenge includes a title, author, and description, and other users can “accept” the challenge by clicking a Bet button, which increases a counter. The app supports full CRUD functionality, allowing users to create, view, update, and delete challenges. Additionally, an AI-powered feature analyzes each challenge description to automatically assign a “spiciness” rating (1–10) and a category, making the platform more interactive and engaging.

Time spent: **6** hours spent in total

## Required Features

The following **required** functionality is completed:

* [X] All submitted challenges can be read on the homepage
* [X] A create form allows users to submit a new challenge
* [X] A challenge can be updated once it has been submitted
* [X] A challenge can be deleted once it has been submitted
* [X] The app uses AI to automatically generate a spiciness rating and category for each challenge (Step 9 feature)

## Stretch Features

The following **stretch** functionality is implemented:

* [X] The site displays the total number of users who have indicated they have accepted each challenge

## Video Walkthrough

Here's a walkthrough of the fully completed Timetabled calendar:

<img src="bet.gif" title="Video Walkthrough" alt="Video Walkthrough" />

GIF created with **Snipping Tool**

## What I've done and learned

What I've done is build a full-stack web application using React and Supabase that supports complete CRUD functionality, allowing users to create, view, update, and delete challenge posts. I also implemented a persistent bet count feature that updates both the interface and the database in real time when users interact with a challenge. In addition, I integrated an AI API to analyze user-submitted descriptions and automatically generate a spiciness rating and category, which enhanced the interactivity of the application. What I've learned is how to connect a React frontend to a backend database using Supabase and perform asynchronous operations to manage real-time data. I also learned how to handle API calls, parse and clean JSON responses from an AI model, and securely use environment variables to protect sensitive information. Overall, this lab helped me better understand full-stack development and how to build dynamic, data-driven web applications.

## License

    Copyright 2026 Yumin Jang

The `.env` file is **excluded from version control** for security reasons.
