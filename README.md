# AI Business Reply Generator

## Overview

This project is a multi-language web application that simulates an AI-powered customer support system. It analyzes user-submitted business messages to detect sentiment and issue type, then generates a tailored response based on the situation.

The system is built using three different languages:

* HTML (frontend interface)
* Java (backend server and request handling)
* Python (message analysis and response generation)

---

## How It Works

1. **User Input (Frontend - HTML)**

   * The user enters a customer message into a text box.
   * The user can optionally select a tone (professional, casual, apologetic).
   * The message is sent to the Java backend using an HTTP POST request.

2. **Request Handling (Backend - Java)**

   * A lightweight Java HTTP server listens on `localhost:8000`.
   * It receives the message and tone from the frontend.
   * Java uses `ProcessBuilder` to execute a Python script, passing the input as arguments.

3. **Message Analysis (Python)**

   * The Python script processes the message using a rule-based system.
   * It detects:

     * **Sentiment** (positive, negative, neutral)
     * **Issue Type** (refund request, delayed order, damaged product, billing issue, etc.)
   * It uses keyword matching and scoring to classify the message.
   * Based on the detected issue, it generates a structured response.

4. **Response Formatting**

   * Python returns structured output:

     ```
     SENTIMENT:...
     ISSUE:...
     REPLY_START
     ...
     REPLY_END
     ```
   * Java sends this output back to the frontend.

5. **Display (Frontend)**

   * JavaScript parses the structured response.
   * The webpage displays:

     * Detected sentiment
     * Issue type
     * Generated reply

---

## Features

* Rule-based sentiment analysis
* Issue classification using keyword scoring
* Dynamic response generation based on detected issue
* Multi-language architecture (HTML + Java + Python)
* Structured output parsing for clean UI display
* Simple and interactive user interface

---

## Example

**Input:**

> "I am very upset because my order still hasn’t arrived and I want a refund"

**Output:**

* Sentiment: negative
* Issue Type: refund request
* Generated reply:
  A professional, apologetic response addressing the refund and delay

---

## How to Run

1. Compile and run the Java server:

   ```
   javac src/Main.java
   java -cp src Main
   ```

2. Make sure Python is installed and accessible via:

   ```
   python3
   ```

3. Open `index.html` in your browser.

4. Enter a message and click **Generate Reply**.

---

## Future Improvements

* Integrate a real AI model (e.g., OpenAI API) for more advanced analysis
* Improve classification using NLP techniques instead of keyword matching
* Deploy as a web app instead of running locally
* Enhance UI with better styling and layout
* Add more detailed analytics (confidence scores, multiple issue detection)

---

## Notes

This project focuses on simulating AI-driven workflows using rule-based logic while demonstrating how multiple programming languages can work together in a single system.
