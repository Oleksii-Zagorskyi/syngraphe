---
case: case-209-en-server-patching
language: en
invented: true
---

# Standard Operating Procedure: Server Patching

## Purpose and scope

This procedure sets out how the Organisation plans, tests and applies patches to its servers.
It applies to every server that is part of a production system, as "production system" is defined in section 2 of the Change Management Procedure.
Such a server is called a "server in scope" in this procedure.

Every application of a patch batch to servers in scope is a change.
The Change Management Procedure governs the class, the request, the approval and the record of that change.

## Terms

- A patch is a software update that a vendor releases for the operating system or the firmware of a server.
- A patch batch is the set of patches that the Patch Coordinator plans to apply together under one change request, with the list of servers in scope to which they apply.
- The patch register is the record in which the Patch Coordinator and the System Administrator log patches, testing results and patching results.
- The trial group is the group of servers outside every production system that the System Administrator keeps configured in the same way as the servers in scope.
- The maintenance window is the weekly period from 22:00 on Wednesday to 02:00 on Thursday.
- A server meets the pass condition when it has restarted successfully and every monitored service on it reports a healthy state.
- "Change", "change request", "change requester" and "change record" have the meanings given in section 2 of the Change Management Procedure.
- An emergency change is a change that applies a patch which the vendor marks as critical.

## Planning

On the first working day of each week, the Patch Coordinator records in the patch register every patch that vendors have released since the previous weekly review.
The Patch Coordinator excludes a patch only if it applies to no server in scope, and records the exclusion and its reason in the patch register.
The Patch Coordinator places every other patch, and every patch returned to planning, in a patch batch.

## Testing

The System Administrator installs the patch batch on every server of the trial group and then observes the trial group for at least 48 hours.
For a patch batch that the Patch Coordinator intends to propose as an emergency change, the observation lasts at least 2 hours instead of 48 hours.
A patch batch passes testing only if every server of the trial group meets the pass condition at the end of the observation.
The System Administrator records the testing result in the patch register, and the Patch Coordinator confirms it there.
The Patch Coordinator does not act as System Administrator for a patch batch that the Patch Coordinator planned.
The Patch Coordinator withdraws a patch batch that did not pass testing, and every patch in it returns to planning at the next weekly review.

## Change request

After confirming that a patch batch has passed testing, the Patch Coordinator raises a change request for it under section 4 of the Change Management Procedure and is the change requester for that change.
The Patch Coordinator proposes the class of the change under section 3 of the Change Management Procedure.
If the Patch Coordinator considers that the change meets the definition of an emergency change, the Patch Coordinator submits the change request under section 6 of the Change Management Procedure.
The System Administrator applies no patch to a server in scope before the change is approved under section 5 or, for an emergency change, under section 8 of the Change Management Procedure.

## Applying

The System Administrator applies an approved patch batch in the first maintenance window that begins after the approval.
The System Administrator applies a patch batch approved as an emergency change at the time set under section 6 of the Change Management Procedure instead of in the maintenance window.

Before patching a server, the System Administrator takes a snapshot of it and checks that the snapshot is complete.
If the snapshot is not complete, the System Administrator leaves that server unpatched.
In a maintenance window, the System Administrator begins patching a server only before 01:00 and leaves unpatched every server on which patching has not begun by 01:00.

After patching a server, the System Administrator checks whether it meets the pass condition.
If it does not, the System Administrator restores the server from its snapshot and completes the restore even if the maintenance window has ended.
Before closing the work on a patch batch, the System Administrator records in the patch register, for each server, whether it was patched, restored or left unpatched.

## Recording the outcome

The Patch Coordinator records the outcome of the change in the change record under section 7 of the Change Management Procedure.
Where a server was restored or left unpatched, the Patch Coordinator returns the patches of the batch to planning for that server at the next weekly review.

## Review of this procedure

The Patch Coordinator reviews this procedure once in each calendar year and proposes amendments.
The Head of IT Operations approves amendments to this procedure.
