---
title: "Review and approval"
description: "Check documents in the Review queue, correct them in the review workspace, approve or reject them, and follow the export."
---

## Review queue

Documents that need a person wait in the Review queue.

### Open the queue

In the menu, click **Review**. You need the Manual Review Operator, Processing Supervisor or Tenant Administrator role.

![The Review Queue: documents that need review, with type, schema, classification confidence, status and assignee.](../../../assets/screenshots/review-queue.png)

### Columns

| Column | Meaning |
|---|---|
| **Document** | The file. Click it to open the review workspace. |
| **Schema** / **Type** | What the document was classified as. |
| **Classification Confidence** | How sure Bold IDP is about the document type. |
| **Status** | Needs review, or in review (and by whom). |
| **Assigned To** | The reviewer, or **Unassigned**. |
| **Updated** | Last change. |

### Filter the queue

Use the tabs above the list:

| Tab | Shows |
|---|---|
| **Needs Review** | Documents waiting for a reviewer. |
| **In Review** | Documents someone has open now. |
| **All** | Every document in the queue. |
| **Assigned to Me** | Documents assigned to you. |

Click **Open Documents** to go to the full Documents list.

### Why a document is in the queue

![A document goes to review when its type is not recognised with enough confidence, a field is below its confidence threshold, or a validation rule fails; otherwise it is auto-approved.](../../../assets/flow-review-why.svg)

- A field's confidence is below its threshold.
- A validation rule failed, such as a required field that is empty.
- The document type could not be recognised with enough confidence.

## Review workspace

Check and correct extracted data side by side with the original document.

### Open a document for review

In the **Review queue**, click the document. What happens next depends on whether someone else is reviewing it:

| The document is | What you see |
|---|---|
| Free | It opens for editing at once and is locked to you. The banner shows **Locked by You**. |
| Being reviewed by someone else | It opens read-only. The banner **Document Under Review** names the reviewer. |
| Assigned to someone else | It opens read-only. Tenant Administrators can still edit it. |

If you have the document open read-only and the other reviewer leaves it, Bold IDP asks **Document Available for Review**:

- Click **Yes, Start Reviewing** to take over. The document is now locked to you and you can edit it.
- Click **No, Continue Viewing** to stay in read-only mode.

If you do not answer within 30 seconds, the question closes and the document stays read-only.

![The review workspace: the document on the left, with each extracted value outlined, and the Extraction Fields panel on the right.](../../../assets/screenshots/review-workspace.png)

### Correct the data

- The page is on one side and the fields are on the other. Fields that need attention are highlighted.
- Click a field to see where its value was found. Type the correct value.
- For tables, edit cells, add rows or delete rows.
- Click **Save Draft** to keep your edits without finishing the review.

### The review lock

Only one person can edit a document at a time. While you hold the lock, the banner shows **Locked by You**. Everyone else can view the document but not change, approve or reject it.

- If you are inactive, Bold IDP warns **Are you still reviewing?** before it releases the lock. Click **Continue Reviewing** to keep it.
- To stop without finishing, click **Save Draft** and leave the page. The lock is released, and a colleague can take over.
- If the banner shows **Connection lost**, editing is paused and your edits stay on screen. Bold IDP tries again by itself. Click **Refresh** to check at once: if the document is still locked to you, you can go on; if not, the banner tells you why.

**Important:** If you lose the lock, your edits stay on screen but cannot be saved until you get a new lock. Click **Re-open** to try again.

#### Release another user's lock

**Who can do it:** **Tenant Administrator**. Other roles do not see this option.

Use this when a reviewer left a document open and someone else has to continue.

1. In the **Review queue**, open the menu in the row of the document and click **Release Review Lock**. Or open the document and click **Release Review Lock** in the banner.
2. Confirm. From the queue, click **Release Lock**. In the document, click **Release & Take Over** to continue the review yourself.

**Caution:** The other reviewer loses edit access and every edit that is not saved.

### Assign a document to a specific user

**Who can do it:** **Tenant Administrator** and **Processing Supervisor**.

1. In the **Review queue**, open the menu in the row of the document and click **Assign Review**. Or open the document and click **Assign**.
2. Choose the **Reviewer**. The list shows active users with a review role and how many open reviews each has. To take the document yourself, click **Assign to Me**.
3. Optionally, add **Comments for the Reviewer**. They are shown when the reviewer opens the document.
4. Click **Assign**.

The reviewer finds the document under **Assigned to Me** in the Review queue. Other reviewers can view it but not edit it; Tenant Administrators can.

To give the document to another person later, do the same steps with **Reassign Review**. If someone is reviewing the document at that moment, only a Tenant Administrator can reassign it. That person's lock is released, and edits that are not saved are lost.

## Approve or reject

Finish a review by approving the data or rejecting the document.

![Documents that pass every check are auto-approved; others are reviewed, then approved and exported, or rejected with a reason.](../../../assets/flow-approval.svg)

### Approve

1. Fill in every required field and fix any wrong value. The progress bar shows how many fields still need review. **Approve** stays off until none are left.
2. Click **Approve**. There is no confirmation step: the document is approved at once and the **Review queue** opens again.

If a value breaks a rule of the schema, the document is not approved and a message names the problem. Correct the value and click **Approve** again.

After approval, the data is sent to the destinations. See [Export after approval](#export-after-approval).

### Reject

1. Click **Reject**.
2. Choose a **Reason**. It is required.
3. Click **Reject**.

| Reasons |
|---|
| Validation Failure |
| Incorrect Extraction |
| Incorrect Classification |
| Low Confidence Extraction |
| Poor Document Quality |
| Missing Information |
| Duplicate Document |
| Other |

**Important:** Rejecting does not save your edits. Click **Save Draft** first if you want to keep them.

### Automatic approval

When every field meets its confidence threshold and every rule passes, Bold IDP approves the document without a review. It is shown as **Auto-approved**, and its data is exported the same way.

## Export after approval

How approved data reaches your systems, and how to check or retry a delivery.

### How export works

When a document is approved, by a reviewer or automatically, Bold IDP sends its data to every active [destination](./integrations/destinations) set up for its schema. Each attempt is recorded.

If no destination is set up, nothing is sent and the document shows **Not Exported**. This is not an error. You can still download the data.

### Check the export status

- The **Export** column in the Documents list shows the latest result.
- Click the export status to open **Export details**: the destination, every attempt with its request and response, the payload snapshot and its hash, and the history.

![Export details for a document: destination, mapping, attempts and the failure reason. This screenshot is from an earlier version, in which a missing destination was shown as a failed export.](../../../assets/screenshots/export-details.png)

### When an export fails

1. Open the export details and read the **Failure** and the response.
2. Fix the cause, for example a wrong password in the destination or an unreachable server.
3. Click **Retry Export** on the document.

### Download the data yourself

In the [Document viewer](./documents#document-viewer), use the export menu to download **JSON**, **XML**, **CSV** or **Excel**.
