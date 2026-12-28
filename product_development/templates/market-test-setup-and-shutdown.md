# Market Test Setup And Shutdown (Template)

A checklist for the accounts, money, outreach and data a real market test needs,
and for closing them when the test stops. Fill it in before the first account is
opened. Each item still needs its own authorization; this list records what was
approved, it does not grant anything. Delete rows that don't apply.

| Field | Value |
| --- | --- |
| Test plan version | |
| Decision date and options | [e.g. go / narrow / pause / stop by a set date] |
| Stop checks | [written and dated before any work; who decides] |

## 1. Ownership and money

| Item | Decision | Owner |
| --- | --- | --- |
| Whose name accounts are in (shared organization or a person) | | |
| Who owns the code, data and other artifacts the test produces | | |
| Payment method and spending cap | | |
| Who approves spending | | |
| How shared costs are split | | |

## 2. Accounts and services

List every service before it is used: code hosting and tracking, databases or
hosting, email sending, payment links or checkout, outreach tools (calling,
texting, email sequences), recording and transcription, analytics.

| Service | Purpose | Account owner | Plan and cost | Renews | Where its keys live | Shutdown step |
| --- | --- | --- | --- | --- | --- | --- |

Keep payment links in test mode until the owners approve live payments. Email
sent to prospects may need a sending domain, a sender identity and a postal
address in the footer; check the rules where recipients are.

## 3. Outreach and consent

- Channels approved, and who approved each one.
- How the sender or caller is identified in the first sentence, including when
  an automated agent places a call or sends a message.
- How opt-out requests are honored, and a do-not-contact list checked before
  every contact.
- Incentives: amount, how and when they are paid, and who pays.
- Legal review of calling, recording and email rules where participants are.
  The rules differ by place and by channel; record the questions and answers.

## 4. Data

| Data | Collected from | Stored in | Who can see it | Retention | Deletion promised? |
| --- | --- | --- | --- | --- | --- |

Some tools delete recordings or transcripts on their own schedule. Export what
the learning record needs before that happens. Record where notes, transcripts
and the learning record live.

## 5. While the test runs

- Log spending against the cap.
- Log every outreach attempt and its outcome, including no answer.
- Check the do-not-contact list before each contact.

## 6. Pause, stop permanently or move into production

Work through every row above. Mark each one done, kept on purpose, or blocked.

**Record the decision.** The decision, date and who decided; what would have to
change to reopen the idea; where the code, data and documents now live.

- **Pause:** List what stays active, who pays ongoing costs and when to revisit.
- **Stop permanently:** Retire test services and date the closure in the workspace.
- **Move into production:** Name the person taking over each service, confirm
  they accept billing and operational responsibility, and retire test-only resources.

**Before each action**, confirm the owner approved that specific action, including
refunds, participant contact, cancellations, data deletion and key rotation.
Mark anything awaiting approval **blocked** and do not proceed with that action.

- Settle promised incentives and refunds. Notify participants and waitlist
  sign-ups of the actual decision where appropriate, respecting opt-outs.
- Stop retired schedules, automated sends, payment links and outreach.
  Cancel or downgrade unneeded plans before renewal.
- Export permitted records before closing accounts. Honor deletion commitments
  and retain the do-not-contact list to respect opt-outs.
- Remove obsolete access. Rotate or revoke retired credentials after checking
  dependencies on services that will stay live.

**Verify:** Check upcoming recurring charges against the services intentionally
kept. Confirm scheduled jobs and automated sends stopped where intended and
retired payment links are inactive. Assign an owner and due date to every
outstanding commitment, including blocked actions.
