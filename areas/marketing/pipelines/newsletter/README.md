---
title: The monthly newsletter
steps:
  - { id: draft, title: Draft the newsletter }
  - { id: voice-review, title: Read it against the bakery's voice, review_of: draft }
  - { id: photos, title: Pick two photos from this month, after: [draft] }
  - { id: send, title: Send it to the mailing list, after: [voice-review, photos], gate: owner }
---
# The monthly newsletter

## draft

Lead with what is new in the shop this month, then one recipe or story, then the hours. Under 300 words.
Save it as `areas/marketing/newsletter/<month>.md`.

## voice-review

A different agent from the one that drafted it reads the draft against `rules/voice.md` and lists what to change.

## photos

Two photos from this month's folder, named in the draft where they go.

## send

An owner gate: sam reads the final draft and approves it. Only sam sends email.
