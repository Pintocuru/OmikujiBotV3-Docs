> Trigger condition: first comment

- It greets users on their first comment ever, their first comment in a while (about a week), or their first comment in that stream.
  - It references "OneComme" data for this determination.
  - For that reason, even if a user is not actually new, they are treated as new if there is no user data. Thank you for understanding.
- What happens if someone who is not new comments "first time here"...?

**How to test with the Comment Tester**

![](../../../images/usage-1792771550920.webp)

- In OmikujiBOT v1.2 and later, you can test the "newcomer detector" by checking the following options in the Comment Tester's "Other" section:
  - `NEW comment`: first-time viewer
  - `NEW comment` + `Revisit`: returning after a while (1 week or more since the last comment)
  - `Revisit`: first comment in this stream

**Fake newcomers**

> Trigger words: `first time(?!...)` / `はじめまして`
> Trigger condition: when the user's total comment count is 6 or more

- It responds with a retort to users who comment "first time here" when they are not actually new.
  - If the comment count is 5 or fewer, an "actually new" version is also provided as an accepted case.
- When multiple accounts are used, the same person may be judged as "new" because OneComme cannot distinguish between accounts.
