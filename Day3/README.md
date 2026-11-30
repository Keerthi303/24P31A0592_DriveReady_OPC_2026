# Day 3 – Biryani House Chatbot

## About the Project
This project is a simple AI-powered chatbot built using LangChain and Groq. It acts as a virtual assistant for Biryani House and answers customer questions about menu prices, food items and extra raita.

## Technologies Used
- Python
- LangChain
- Groq API
- Google Colab
- CSV

## Tasks Completed

### Task 1 – Basic Chatbot
- Created a chatbot for Biryani House.
- Added menu details and prices.
- Used system prompts to control chatbot responses.
- Added conversation history to remember previous messages.
- Set a limit for storing chat history.

### Task 2 – Testing
- Created a CSV file containing 10 test questions.
- Tested menu prices, quantity calculations and unknown queries.
- Checked whether chatbot responses included the expected answers.

### Task 3 – Improved System Prompt
- Updated the system prompt with stricter rules.
- Prevented the chatbot from guessing unknown information.
- Made it respond with a fixed message for unsupported queries.

### Task 4 – Temperature Testing
- Changed the model temperature to 1.0.
- Ran the test cases multiple times.
- Observed the chatbot responses and checked whether all test cases passed.

## Sample Menu

| Item | Price |
|---|---:|
| Chicken Biryani | Rs 250 |
| Mutton Biryani | Rs 350 |
| Veg Biryani | Rs 180 |
| Extra Raita | Rs 30 |

## Test Results

- Total test cases: 10
- Passed: 10
- Failed: 0
- Pass rate: 100%

## Learning Outcome
Through this task, I learned how to create a chatbot using LangChain and Groq, maintain conversation history, write effective system prompts, create CSV test cases and compare chatbot responses at different temperature settings.

## Conclusion
This task helped me understand the basics of building and testing an AI chatbot using Python, LangChain and Groq.
