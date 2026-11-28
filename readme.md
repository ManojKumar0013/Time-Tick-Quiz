# Time Tick Quiz

A five-question terminal trivia game powered by the Open Trivia Database. Pick a category, difficulty and question format, then type each answer as it appears in the list.

![Quiz flow from category selection to an answer or a timer expiry](docs/images/guide.png)

## Start a quiz

Use Python 3 from a terminal with internet access. From this repository, run:

```sh
python -m pip install requests
python TimeTickQuiz.py
```

The game fetches the current category list at startup. Enter a **category ID** from that list, choose **1–3** for easy, medium or hard, then **1** for multiple choice or **2** for true/false. The final score uses the number of questions the API actually returned.

## What to expect

- Options appear in a random order. Type the answer text, including its capitalization.
- After 15 seconds the timer reveals the correct answer. Terminal input still waits for Enter before the next question begins, and the current implementation can score a late answer.
- The display decodes HTML entities. Comparison uses the API’s original answer string, so a displayed answer containing a decoded symbol can be marked incorrect.
- If the selected combination returns no questions, try another category or difficulty.

## Inside the script

| Function | Job |
| --- | --- |
| `fetch_categories` | Retrieves category names and IDs |
| `fetch_questions` | Sends the chosen filters to the question endpoint |
| `ask_question` | Shuffles choices, runs input and timer threads, and totals the score |

[Read the Python implementation](TimeTickQuiz.py) · [Open Trivia Database](https://opentdb.com/)
