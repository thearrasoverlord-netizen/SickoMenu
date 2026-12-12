# Chat polls

Polls are tracked by the SickoMenu client whose local `PollOwnerFriendCode` matches the creator. This lets the configured owner create polls without being the lobby host. The owner client receives the lobby chat messages, tracks votes by Among Us Player ID, and publishes announcements/results.

## Local owner setup

Do not commit your Friend Code to the repository. In your local SickoMenu configuration file:

`SickoMenu/sicko-config/<selected-config>.json`

add or edit this JSON property:

```json
"PollOwnerFriendCode": "YOUR_FRIEND_CODE"
```

Use the Friend Code of the account that will own the polls. The value is stored in the local config by SickoMenu and is not hardcoded in the source. Other clients should leave this property empty; they do not need to configure the poll owner.

## Commands

- `/cpoll new "Question" 30 (Option A) (Option B)` — create a poll with the next available ID.
- `/cpoll 12 "Question" 30 (Option A) (Option B) (Option C)` — request a specific ID; a duplicate ID is replaced with the next available ID.
- `/startpoll` — alias for `/cpoll`.
- `/vote A` — vote for an option. Players can change their vote while the poll is active.
- `/endpoll 12` — end an active poll and publish its results; a pending poll is cancelled.
- `/cancelpoll 12` — cancel a poll and show its available results privately to the owner.
- `/polls` — show the active poll and FIFO queue privately to the owner.
- `/pollinfo 12` — show current or final results and individual votes privately to the owner.
- `/pollresult 12` — retrieve results after a poll has ended.

Questions must be quoted. Options must be enclosed in parentheses; provide 2–4 options. Duration is in seconds and must be at least 5. Pending polls do not start their timer until they become active. Poll IDs are retained for the current game session and are not reused. Votes are counted by Player ID; disconnecting players are removed from the active poll's eligibility and their vote is removed. Ghosts may vote.

Results are public when a poll ends. Interim details and poll administration output are private to the owner.
