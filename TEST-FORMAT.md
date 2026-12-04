# How to add a test

The site is `index.html` plus a `tests/` folder. `index.html` contains the first test (English Tenses Test). Every other test is one JSON file in `tests/`.

## Add a test in two steps

1. Upload the test file to `tests/`, for example `tests/past-continuous.json`. The file name without `.json` is the test's id. Use only letters, digits and hyphens.
2. Add one line for it to `tests/index.json`:

```json
[
{"id": "past-continuous", "title": "Past Continuous Test", "description": "36 questions."}
]
```

`tests/index.json` is the list people choose from. The built-in test is always first; the tests in this list follow in the same order. With more than one test, the site opens on the list and each test gets its own link: `https://your-site/#past-continuous`.

Do not change the order of questions or options in a test that people have already taken. Results are saved by position, so an old result would no longer match. Fixing a typo in a text or an explanation is fine.

## The test file

```json
{
  "title": "Past Continuous Test",
  "description": "36 questions.",
  "intro": "One line shown under the title.",
  "cheer": "Well done, Yana!",
  "sections": [
    {
      "name": "Past Continuous",
      "nameUk": "Past Continuous (минулий тривалий час)",
      "use": "Actions in progress at a moment in the past. Signal words: at 5 o'clock yesterday, while, when.",
      "rule": [
        {"form": "pos", "text": "was / were + verb-ing", "example": "She was reading."},
        {"form": "neg", "text": "wasn't / weren't + verb-ing", "example": "She wasn't reading."},
        {"form": "q", "text": "Was / Were + subject + verb-ing?", "example": "Was she reading?"}
      ],
      "questions": [
        {
          "type": "choice",
          "form": "pos",
          "text": "At 8 o'clock I ___ dinner.",
          "options": ["was having", "were having", "had", "am having"],
          "answer": "was having",
          "explain": "I: was + verb-ing.",
          "explainUk": "I (я): was + дієслово з -ing."
        },
        {
          "type": "gap",
          "form": "neg",
          "text": "They ___ (not / sleep) at midnight.",
          "answers": ["weren't sleeping", "were not sleeping"],
          "explain": "They: weren't + verb-ing.",
          "explainUk": "They (вони): weren't + дієслово з -ing."
        },
        {
          "type": "build",
          "form": "q",
          "words": "what / you / do / at 6",
          "answers": ["What were you doing at 6?"],
          "explain": "Question word + were + you + verb-ing.",
          "explainUk": "Питальне слово + were + you + дієслово з -ing."
        }
      ]
    }
  ]
}
```

### Test fields

| Field | Required | Meaning |
|---|---|---|
| `title` | yes | Name of the test. |
| `description` | no | Short line in the list of tests. Repeat it in `tests/index.json`. |
| `intro` | no | One line under the title. |
| `cheer` | no | What the cat says when a whole section is correct. Default: "Well done!" |
| `sections` | yes | One or more sections. Each becomes a tab. Any number of sections works; more than three scroll sideways on a phone. |

### Section fields

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Tab name. Also starts every English explanation ("Past Continuous. …"). Keep it short. |
| `nameUk` | no | Starts every Ukrainian explanation. Usual form: English name plus the Ukrainian name in brackets. |
| `use` | no | One line under the section title: when the tense is used, signal words. |
| `rule` | no | Rows of the "Show the rule" box: `form` (optional), `text`, `example` (optional). |
| `questions` | yes | Any number of questions, in the order they are shown. |

### Question fields

Every question has `type`, and may have `form`, `explain` and `explainUk`.

- `form`: `"pos"`, `"neg"` or `"q"` (positive, negative, question). It shows the + − ? marker and counts toward the score by form. Leave it out for tests that are not about sentence forms; the form columns then disappear.
- `explain`: one short rule in English, shown after every answer.
- `explainUk`: the same rule in Ukrainian, offered only after a wrong answer. Keep English forms and examples in English inside it.

| `type` | Fields | How it works |
|---|---|---|
| `choice` | `text`, `options`, `answer` | Tap one option. `text` has one `___` gap, or none for a question like "Which sentence is correct?". `answer` must be exactly one of `options`. Put the correct option in different positions across questions. |
| `gap` | `text`, `answers` | Type the missing words. `text` must have exactly one `___`. Give the verb in brackets: `(not / sleep)`. |
| `build` | `words`, `answers`, `task` | Type a whole sentence. `words` is the prompt, for example `she / work / here`. `task` is the instruction line; default: "Make a question from these words:". |

### How typed answers are checked

- Capital letters, extra spaces and the final `. ? ! ,` are ignored.
- Straight and curly apostrophes are the same.
- A missing apostrophe (`doesnt`) counts as correct, with a reminder.
- List every acceptable form in `answers`: the short and the full form (`"isn't working"`, `"is not working"`, `"'s not working"`). The first two are shown as the correct answer.

### Checks before uploading

- The file is valid JSON (double quotes, no comma after the last item).
- Every `choice` has its `answer` among its `options`, and only one option is correct.
- Every `gap` text has exactly one `___`.
- No second answer is also correct. For example "Is the shop open?" and "Does the shop open?" are both possible, so avoid such gaps.

If a file has a mistake, the site says which section and question is wrong when the test is opened.

`example-test.json` in this package is the built-in English Tenses Test in this format: 3 sections, 54 questions.
