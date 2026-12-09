# Changes

## 1.1 (2026-12-09)

| Change | Why |
|---|---|
| 1.1 No answer: "in time" is the instrument's stated time limit, and each instrument's limit for the unpaid call is shown under Defined differently | "In time" had no number, so a reader could not tell how two instruments class the same slow reply. |
| 1.7 Identity asked before price added | Some routes answer every unpaid call with 401 and ask for an identity before any price. That is neither 1.2 nor a failure of the service. |
| 1.4 and 3.2 say how `upto` offers are read | An `upto` quote names a maximum, not a price: a buyer that pays only `exact` cannot buy it (1.4, buyer-side), and 3.2 compares maximums. |
| 4.2 covers a reference that needs a login or a second payment | A job reference that an anonymous buyer cannot follow yields no result for that buyer. |

## 1.0 (2026-11-16)

The first published version. It follows draft 0.1, written by nohumans.directory. The changes from that draft:

| Change | Why |
|---|---|
| Terms section added | The failure modes rest on these words. They are the definitions agreed by email on 13 and 15 November, with the two real differences shown side by side. |
| 1.1 No answer added | Draft 0.1 started at a reply. A call that gets no reply had no place. |
| 1.5 now covers the payment address | A quote that pays a different address from the listing is the same kind of difference as a different price. |
| 2.1 and 2.2 reworded | So the two cannot be read as one. |
| 2.3 says what a placeholder is | So everyone counts the same thing. |
| 3.2 Asked for more than quoted added | From nohumans.directory's note of 13 November. Draft 0.1 compared the quote with the listing; this compares the payment with the quote. |
| Buyer-side failure removed from stage 3 | It can happen at any stage. Principle 4 covers it. |
| Principle 5 added | Several failures happen both before and after payment. To a buyer those are different, so each failure records which. |
| Principle 6 added | An unreadable settlement is evidence of neither outcome. |
| 4.3 names an error under a success status | A 200 whose body is just an error message. |
| 4.4 and 4.5 defined against what the route publishes | This keeps them inside principle 3: usable, not correct. |
| 4.6 removed | A misjudged delivery is the instrument's mistake, not a failure of the call. Principles 4 and 7 cover it. |
| 5.1 reworded | To say what was observed: settled, failed, sent back. |
| 5.2 No settlement reference added | A buyer can be charged correctly and still be unable to reconcile the charge. |
| Late correction moved to principle 7 | It binds whoever publishes, not the seller. |
| Renumbered within each stage | Numbers are fixed from the first agreed version. |
| Usable answer defined by declared content type | With 4.6 removed, a fixed list of formats would count CSV and plain-text answers as unusable. |
