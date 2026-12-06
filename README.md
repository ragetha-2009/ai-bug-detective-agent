# 🐞 AI Bug Detective & Code Fixing Agent

An AI agent that finds bugs in Python code, explains the error in simple beginner-friendly words, and suggests the corrected code.

## How it works

1. The user gives buggy Python code.
2. The agent **runs the code** and captures the error message.
3. The error and code are sent to the **Google Gemini API**.
4. Gemini **explains the error in simple words** and shows the **corrected code**.

## Technologies used

- Python
- Google Gemini API (google-generativeai)
- Google Colab

## How to run

1. Open Google Colab and create a new notebook.
2. Install the library:
   ```
   !pip install -q google-generativeai
   ```
3. Paste the code from `untitled0.py` into a cell.
4. Run it and paste your own Gemini API key when asked.
5. Call `bug_detective(your_code)` to test.

## Example

Input code:

```python
numbers = [1, 2, 3]
print(numbers[5])
```

Output: the agent shows `IndexError: list index out of range`, explains it using a simple "numbered lockers" example, and gives the corrected code.

## Screenshots

See the screenshot files in this repository.

## Note

The API key is **not** stored in the code. It is entered by the user at run time for safety.

## Author

Ragetha
