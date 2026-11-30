---
case: case-344-en-server-backups
role: accepted
language: en
invented: true
---

# Standard Operating Procedure: Backup of Servers

## 1. Purpose and scope

This procedure sets out how the Organisation backs up its servers, checks the backups and verifies that a server can be restored from them.
It applies to every server listed in the Server Register.
Restoring a server after an incident is outside this procedure and is governed by the Incident Recovery Procedure of the Organisation.

## 2. Terms

A working day is a day from Monday to Friday that is not a public holiday observed by the Organisation.
All times in this procedure are the local time of the head office of the Organisation.
A full backup is a copy of all data of a server.
An incremental backup is a copy of the data of a server that changed since the previous backup of that server.
A failed job is a backup job that did not complete or that completed with errors.

## 3. Server Register

The IT Manager enters each new server in the Server Register before the server goes into production.
The IT Manager notifies the System Administrator by email on the working day on which the entry is made.
The System Administrator adds the server to the schedule in section 4 within two working days after that notification.

## 4. Schedule

The System Administrator configures the backup system to run the following jobs for every server in the Server Register.

- An incremental backup starts at 01:00 on each day from Monday to Saturday.
- A full backup starts at 01:00 on each Sunday.

The System Administrator copies the first full backup of each calendar month to the offsite storage on the first working day after that backup completes.

The System Administrator configures the backup system to keep each backup for the following period and to delete it at the end of that period.

- An incremental backup is kept for 14 days.
- A full backup is kept for 8 weeks.
- An offsite copy is kept for 12 months.

The System Administrator may change the schedule or a retention period only after the IT Manager approves the change in writing.

## 5. Daily check

By 10:00 on each working day, the System Administrator checks the report of the backup system for every job that ran since the previous check.
The System Administrator records the check and each failed job in the Backup Log by 12:00 on the same working day.

The System Administrator starts each failed job again on the working day on which the failure is found.
The System Administrator records the outcome of the repeated job in the Backup Log on the day on which that outcome is known.
If the repeated job is again a failed job, the System Administrator notifies the IT Manager by email within one hour after finding that failure.
The IT Manager decides the corrective action and instructs the System Administrator in writing by the end of the next working day after the notification.
The System Administrator carries out the instruction within the period stated in it and records the result in the Backup Log on the day on which the action is finished.

## 6. Restore drill

Within the first ten working days of each calendar quarter, the IT Manager selects one server from the Server Register and notifies the System Administrator of the selection by email.
Within twenty working days after that notification, the System Administrator restores the selected server from its most recent full backup into a recovery environment that has no connection to the production network.

The drill is passed when all of the following conditions are met.

- The restored server starts.
- The checksums of the restored files match the checksums that the backup system recorded when the backup was made.
- The time from the start of the restore to the start of the restored server is 8 hours or less.

The drill is failed when any of these conditions is not met.

The System Administrator records the result of the drill and the measured time in the Backup Log within two working days after the drill ends.
The IT Manager reviews the record of the drill and signs it within five working days after it is entered.

After a failed drill, the IT Manager instructs the System Administrator in writing on the corrective action within five working days after signing the record.
The System Administrator carries out the instruction and repeats the drill on the same server within twenty working days after receiving the instruction.
The rules of this section 6 apply to the repeated drill.

## 7. Monthly review

Within the first five working days of each calendar month, the IT Manager reviews the entries of the Backup Log for the previous calendar month.
The IT Manager records the date of the review and each finding in the Backup Log on the day of the review.
The System Administrator corrects each finding within ten working days after it is recorded and records the correction in the Backup Log on the day on which it is made.
