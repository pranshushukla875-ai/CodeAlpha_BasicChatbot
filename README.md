# CodeBot: Basic Chatbot

A simple rule-based chatbot written in Python, built as **Task 4** for CodeAlpha.

## Features

- Responds to greetings and common phrases
- Ignores letter case and extra spaces at the start or end
- Shows a help message
- Prompts you if you enter nothing
- Gives a default reply for unknown input

## Supported Inputs

| Type this | CodeBot will |
| --- | --- |
| `hello`, `hi`, `hey`, `hii`, `hello there` | Greet you |
| `how are you`, `how are you doing`, `how its going` | Say how it is doing |
| `what is your name`, `what's your name`, `your name`, `who are you` | Introduce itself |
| `help`, `what can you do` | List what you can talk about |
| `thank you`, `thanks`, `thank u` | Acknowledge your thanks |
| `good morning`, `good night` | Return the wish |
| `bye`, `goodbye`, `exit`, `quit`, `see you` | Say goodbye and exit |

> Input must match a phrase exactly, so punctuation such as `hello!` is not recognized.

## Requirements

- Python 3
- No external libraries

## How to Run

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
python chatbot.py
```

On some systems, use `python3 chatbot.py` instead.

## Sample Conversation

```text
=== CODEBOT ===
A simple rule-based chatbot
Type 'bye' anytime to exit

You: hi
Bot Hey! Nice to meet you 😊
You: bye
Bot: Goodbye Have a nice day 👋
```

## How It Works

`get_response()` cleans the input and compares it with lists of known phrases. It returns a reply, or `None` for an exit phrase. `main()` runs the chat loop and stops when it receives `None`.

## Possible Improvements

- Ignore punctuation in user input
- Match keywords within longer sentences
- Add more topics and varied replies
