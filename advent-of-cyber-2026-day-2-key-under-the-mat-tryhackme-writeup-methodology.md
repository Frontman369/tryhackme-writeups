# Advent of Cyber 2026 - [Day 2] Key Under the Mat TryHackMe Writeup Methodology

The room info says:

> Save Wareville from weak passwords on the elves' accounts.

I am skipping the story info. You can read that in the room.

## Learning Objectives

By the end of this room, I will be able to:

* Understand what makes a password weak or strong.
* Build a strong password using known best practices.
* Understand password managers and multi-factor authentication (MFA).

## Overview

The room went on teaching about passwords, authentication, how to save accounts and passwords from hackers, and how hackers hack passwords and accounts.

The room ended with the game "PassSec," a game that walks you through how attackers exploit weak passwords and how defenders stop them. After completing each mini-challenge, you receive a flag to answer the questions.

## What I Learned

* **Defense-in-Depth:** First of all, a strong checklist can beat hackers. The more randomness your passwords have, the higher the cost for a hacker to try and break into your account. You are following defense-in-depth.
* **OSINT Exposure:** Next, your social media posts can reveal more than you think. They are clues to a hacker. Should you be targeted personally through OSINT, a hacker can gather sensitive information about you, including your passwords.
* **Password Reuse and Credential Stuffing:** Finally, never reuse your passwords. One unique password for each account is much safer than having one password reused for 20 accounts or more. One breach is all it takes to hack the rest of your accounts, because credential stuffing (taking one leaked login and trying it everywhere) is a real security threat and not to be taken lightly.
* **MFA and Password Managers:** MFA is a solution, as MFA stops breaches. A password manager does exactly that as well, as it is an app that invents and stores a different strong password for every site. You unlock it with one master password, and it remembers all the rest.

## Practical Application

Inspired by this room, I am sharing my own password generators I created;two different types, though not a password manager yet. Give them a try, and please leave a review so I can take them one step further toward development.

Check out the project on [GitHub](https://github.com/Frontman369/Password-Generators).
