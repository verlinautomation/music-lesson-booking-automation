# Lesson Booking Automation for a Multi-Branch Music Store (Demo)

Students book music lessons online, instead of travelling to a branch and waiting days for a call.

**This is a demo project.** The store, students and data are made up. No real money is collected.

**[Watch the demo video (2 min 24 sec)](https://www.youtube.com/watch?v=msJKU0flp3Q)**

## The problem

- Students travel to a branch just to ask about a lesson, then wait 2 to 3 days for a call back.
- Staff spend about 145 minutes a week per branch on calls to teachers, other branches and students.
- Slots are held without payment, and attendance is kept on paper.

These numbers are estimates for one branch, based on my own experience as a music store branch secretary.

## How it works

1. The student fills in one online form: lesson, branch, day and time.
2. The branch and the right teacher both get an email. Staff check the room.
3. The teacher answers Yes or No from a link.
4. After a Yes, the slot is reserved for 3 days, and the student chooses how to pay.
5. When staff set the booking to Paid, the student and teacher get a confirmation, and the student joins the class list.
6. If nobody pays, the student gets a reminder after 2 days. After 3 days, the slot opens again.

![As-built map of the lesson booking system](Lesson%20Booking%20Map-As%20Built.png)

## The 8 Zaps

| # | Zap | What it does |
| --- | --- | --- |
| 1 | Lesson Request to Log | Saves each request in the booking log |
| 2 | Branch Staff Alert | Emails the branch, and warns them if no teacher offers that lesson there |
| 3 | Teacher Request | Finds the right teacher and emails a Yes or No link |
| 4 | Teacher Reply to Log | Saves the teacher's answer and tells the branch the next step |
| 5 | Student Confirmation | When a booking is Paid, emails the student and teacher, and adds the student to the class list |
| 6 | Slot Reservation | Holds the slot for 3 days and sends the student two payment choices |
| 7 | Payment Choice | Sends payment instructions, and tells the branch who to expect |
| 8 | Reservation Expiry | Sends a reminder, then marks the booking Expired if it is still unpaid |

**Tools:** Zapier, Google Forms, Google Sheets, Gmail

## Results

- **Tests:** 8 of 8 test cases passed with made-up students (December 2026). One failed first and passed after a fix.
- **3-day wait:** the reminder and expiry were also tested with the full 3-day wait.
- **Speed:** 13 minutes from request to reserved slot, measured in one test. It depends on how fast the teacher answers.
- **Time saved:** about 2 hours of staff calls a week per branch. This is an estimate, not a measured result.

## Known limits

- Demo only: made-up data and a placeholder payment link.
- It needs a paid Zapier plan, because every Zap has more than 2 steps.
- Some steps are manual. Staff check the room, and follow up if a teacher doesn't reply.

## Files

| File | What it is |
| --- | --- |
| `Zapfile_clean.json` | A cleaned export of the 8 Zaps, to show how they are built |
| `Lesson Booking Map-As Built.png` | A map of what the finished system does |

Email addresses, links and account IDs were removed from the export, so it won't run as it is.
