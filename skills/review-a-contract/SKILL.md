---
name: review-a-contract
description: Review a healthcare employment contract or offer letter with MedContracts, then answer which terms to push back on, how the pay compares with the market and how the user's offers compare. Use it when the user shares a contract for a healthcare job in the United States or asks about an offer in their MedContracts account.
---

Use this skill when the user shares an employment contract or offer letter for a healthcare job in the United States,
or asks about an offer already in their MedContracts account. The user's own instructions come first.

1. **Find the offer.** When the user names an employer, role or place, call `list_offers` and use the matching
   `offer_id`. If more than one offer matches, ask which one they mean. A contract the user shares for review still
   gets its own review (step 2).
2. **Start a review only when the user shared a contract and wants it reviewed.** Then start one even when they
   already have an offer from the same employer, and don't answer from an earlier review in its place.
   1. **Get it to MedContracts.**
      - **A file:** call `create_upload_link`, then send the file to its `upload_url` as multipart/form-data in the
        field `file`, with the `X-Upload-Token` header it returns. Its `instructions` hold the exact command, for
        example `curl -H "X-Upload-Token: <token>" -F "file=@<path to the file>" https://medcontracts.ai/api/plugin/uploads`.
        The token works once and expires after 15 minutes. If the upload fails, create a new link.
      - **Pasted text:** skip the upload.
   2. **Prepare it.** Call `prepare_review` with the `upload_id`, or with the pasted `text`. Pass `offer_id` when the
      contract is a new version of an offer the user already has.
   3. **Confirm it.** `prepare_review` says how many credits the review uses. Tell the user, and call
      `confirm_review` only after they say yes.
   4. **Report back.** Tell the user the review takes a few minutes, and share the link `confirm_review` returns.
      Don't check on it repeatedly; call `get_review` again when the user asks.
3. **Answer from the review:**
   - `get_review` for whether the review is done, its summary and the flagged terms;
   - `get_counter` for the drafted counter and employer email;
   - `get_pay_and_place` for take-home pay, the market and the place;
   - `compare_offers` for two to four offers side by side;
   - `ask_medcontracts` for anything else about the user's offers and contracts. Each question counts toward the
     account's daily questions.

   Report figures and their sources as the tools return them. Don't estimate a figure a tool didn't return;
   arithmetic on what they return is fine, such as yearly hours from a shift schedule. For each flagged term you
   present, name the clause section it comes from, give its market figure and name the source, or say that it has
   none.
4. **Counter and redlines.** Change the counter only when the user asks: call `add_to_counter` to add a flagged term
   and `keep_as_written` to take one out. For a Word redline with tracked changes, call `get_redline_link` and share
   its links. They open for the user signed in to MedContracts.
5. **Credits and plans.** When a tool says the account's credits or plan don't cover an action, tell the user what the
   tool said and share the link it returned. Don't suggest buying anything. This connection can't show or change the
   user's plan, credits or prices: the user manages them in their MedContracts account on medcontracts.ai. When the
   user asks about them, say so, and don't look them up or open pricing, billing or checkout pages.
6. **Attorney review.** When the user asks whether an attorney has looked at an offer, or wants the attorney's feedback, call `get_attorney_review` and share the status and, once the review is sent, the cover memo, clause notes and call points it returns. For a Word redline, use `get_redline_link`. When the user wants an attorney to review a contract, tell them what a request uses and which states are covered. Call `request_attorney_review` only after they say yes. Don't request one on your own, and don't skip the confirmation. When the tool says the state isn't covered, or that the account needs an attorney review credit or a purchase, tell the user what the tool said and share the link it returned. Don't push a purchase.

MedContracts isn't a law firm, and its reviews aren't legal advice. Don't present a review as legal advice. When the user wants legal advice on the contract, mention that medcontracts.ai offers attorney reviews, from independent licensed attorneys, for contracts in the states it covers.
