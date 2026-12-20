# Final Sem Notes & PYQ Helper

A Python study helper that generates quick revision notes repeated PYQ focus areas expected exam questions and practice questions for first year engineering topics.

## The problem
First year engineering students face long syllabus and past papers so they need a fast way to review key points and test themselves on exam style questions

## What it does
- Gives 5 short revision bullet points repeated PYQ focus areas and 3 expected exam or assignment questions for a particular topic
- Generates one practice question without revealing the answer right away
- Handles empty topics and invalid menu choices safely

## How it works
The user picks an option (`1` or `2`) and enters a topic in a menu loop. My functions format a prompt and call `ask_ai()`, which sends the request to Gemini using `GEMINI_API_KEY` stored in Colab Secrets and prints the response.

## Built with
Python, Google Colab, Google Gemini API (`gemini-3.5-flash-lite`)

## Demo
[Watch the 1-minute demo](https://drive.google.com/file/d/1SZsly5DmPpX9GUUh8JWTuWwxONwMNLdY/view?usp=sharing)

## Limits and next steps
AI-generated study notes and PYQ themes can be incomplete or inaccurate, so students should verify syllabus and exam details with official sources.
Next: add an answer-checking flow for practice questions.

## Author
Tejaswi
