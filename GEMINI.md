# BrowserMCP Agent Instructions

This extension provides tools to interact with a web browser using BrowserMCP.

## Capabilities

- Navigate to URLs
- Inspect the DOM
- Click buttons and type text into forms
- Read browser console logs

## Limitations

- It requires an existing Chrome or Chromium-based browser session with the BrowserMCP extension installed and connected.
- It cannot spawn new sessions.
- It cannot work with the local file system (e.g., cannot save screenshots to local disk).
- It is not "headless" and requires a visible browser window.

## Usage

When asked to perform tasks on a web page, use the available BrowserMCP tools. 

Remember that for these tools to work, the user must first install the BrowserMCP Chrome extension, navigate to the target page, and click "Connect" in the extension popup.
