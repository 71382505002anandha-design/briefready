# briefready
Turns vague client project requests into clear briefs: confirmed requirements, unclear wording and missing details, each backed by an exact quote, plus client questions.
# BriefReady

Paste a vague client request. BriefReady turns it into a draft brief that
separates what is Confirmed, what is Unclear and what is Missing, using the
client's own words as proof.

## What it does
- Highlights the original request and labels every point as Confirmed,
  Unclear or Missing, with an exact quote.
- Flags vague wording such as "modern", "ASAP" or "flexible budget".
- Builds an editable draft brief, a deliverables checklist and a ranked list
  of questions for the client, each with a Copy button.
- Provenance Guard checks that every quote exists word for word in the
  original text.
- Client reply loop: paste the client's answer and open points move to
  Confirmed.
- Shows what could go wrong if you guess each missing detail.

## How it works
Rule-based analysis in plain JavaScript that runs in the browser. Nothing is
stored or sent anywhere. The brief is built only from confirmed facts, and
unresolved items print as "To be confirmed".

## Run it
Open index.html in a browser.

## Planned for Round 3
Project-type templates, export and offline mode, and an optional AI
extractor checked by the same Provenance Guard.

Built by R. Anandha Akshaya (team Sparkle) for CodeCrafters India 2026.
