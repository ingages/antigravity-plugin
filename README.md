# Ingages for Antigravity

[Ingages](https://ingages.com) runs live Q&A, polls, word clouds and quizzes for meetings, classes and events. This
plugin connects your Ingages account, so you can run your events by just asking.

## What you can do

- Create an event and get its join code
- Turn your notes into a poll, a word cloud or a quiz
- Open a poll or run a quiz on everyone's phones and the big screen
- Read poll and quiz results
- Approve, highlight, mark as answered or remove audience questions

Changes show up at once on the host page, the big screen and the audience's phones. Participants join at ingages.com
with a 6-digit code or by scanning the QR code.

## Before you start

You need a free Ingages account: https://ingages.com/signup

## Connect

1. Add the plugin and turn it on. From the Antigravity CLI:

   ```bash
   agy plugin install https://github.com/ingages/antigravity-plugin
   ```

2. When Antigravity asks you to sign in, log in on ingages.com and press **Allow**.

There is no API key to copy. Antigravity never sees your password.

## Try

- List my Ingages events and their join codes
- Add a poll to my event: Which day works best for the team lunch? Monday, Wednesday or Friday
- Which Q&A questions are waiting for approval in my event?

## Tools

20 tools, all on the hosted server `https://ingages.com/mcp` (nothing is installed on your computer).

| | Tools |
| --- | --- |
| Read only | `list_events`, `get_event`, `get_poll_results`, `get_quiz_results`, `list_questions` |
| Create and run | `create_event`, `create_poll`, `create_quiz`, `open_poll`, `close_poll`, `run_quiz`, `moderate_question` |
| Change, reset or delete | `update_event`, `update_poll`, `update_quiz`, `reset_poll`, `reset_quiz`, `delete_poll`, `delete_quiz`, `delete_question` |

Opening a poll or starting a quiz puts it on everyone's screens straight away. New polls and quizzes start as drafts
that nobody sees.

## Your data

Ingages only sees and changes the events you own or co-host. No tool deletes a whole event or shows participants'
email addresses. You can disconnect Antigravity at any time from your Ingages account page.

- Support: https://ingages.com/support or info@ingages.com
- Privacy: https://ingages.com/privacy
- Terms: https://ingages.com/terms

By Skyblinks.
