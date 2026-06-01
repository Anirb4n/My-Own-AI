# Max.AI

This project is a single HTML page. In VS Code, do not use the normal **Run Code** button for this file. Run it with a local web server.

## Run In VS Code

1. Open this folder in VS Code:

   `C:\Users\anirb\Documents\Max.ai`

2. Press `Ctrl+Shift+P`.

3. Search for `Tasks: Run Task`.

4. Choose `Run Max.AI`.

5. Open this URL in your browser:

   `http://127.0.0.1:5500`

## Stop The Server

Click the terminal running the task, then press `Ctrl+C`.

## Add A Google AI Studio Key

1. Create an API key in Google AI Studio:

   `https://aistudio.google.com/app/apikey`

2. Paste the key in `max-ai.html` on the `const API_KEY = ...` line.

3. Refresh the browser page.

## Important

The page sends messages to the Google Gemini API from browser JavaScript. If your API key is real, do not share this HTML file publicly because browser code can expose the key.
