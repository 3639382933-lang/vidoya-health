# Community roadmap

## First milestone: share a reading

A fictional participant records a blood pressure reading. At a later appointment they select one clinic, a purpose and an expiry time. They see the exact fields they are sharing and can revoke access. The family helper who arranged the appointment receives no additional access through the booking.

The prototype illustrates the choice and its visible effect. To complete this milestone, contributors can propose a server-side grant model, a way to record access decisions, and acceptance cases for expiry, revocation, family boundaries and retries. These are proposals for review.

## Next milestones

| Proposed work | What a participant should be able to do | First design question |
| --- | --- | --- |
| Family records and reminders | Select a person, record a measurement and set a reminder | How do we distinguish the person recording from the person measured? |
| Report transcription | Compare an extracted measurement with its source and correct it before saving | Which date, unit, source and confirmation fields travel with a value? |
| Clinic discovery and booking | Find a clinic, book a visit and identify the provider responsible for fulfilling it | How do we preserve a booking when record access is later withdrawn? |
| Accessible, multilingual design | Read, understand and withdraw a grant in a preferred language | Can someone using a screen reader confirm exactly who can see what? |

Further ideas include condition-specific questionnaires, medication inventories and reviewed educational content. Use issues to propose scope and evidence before adding these to a release.
