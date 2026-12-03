# Advent of Cyber 2026 - Day 1 - Who's Home? Tryhackme writeup Methodology

The room says:

> McSkidy isn't alone in Wareville. Can she find out who's home by assessing user accounts?

Time to break in!?

## Learning Objectives

By the end of this room, I will be able to:

* Understand what an operating system does and why it keeps track of user accounts.
* Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in.
* Use Local Users and Groups and Event Viewer to review accounts, account creations, and logins.
* Spot a suspicious account and disable it.

## Investigation

It feels like a blue team activity. I am not going through the details, as the room is self-explanatory and handholding for complete beginners.

After my investigation, I listed some account names and checked them for cross verification to find out who the real suspect was:

* ~~vihari~~
* ~~buzz~~
* `[REDACTED]` (The real sus)
* ~~holly (Suspect)~~

Once the suspect was located with enough proof of suspicion, I disabled the account and got the flag:

```text
THM{REDACTED}
```

## Conclusion

Here's what I learned in Advent of Cyber 2026 - Day 1:

I learned to audit Windows user accounts. This was 1/24 rooms. More coming along the way.
