# Noun–verb analysis and scenario walk-through

## Question 1 · From specification to class diagram

The <u>library</u> lets <u>members</u> borrow <u>items</u>. Each <u>item</u> has a
<u>title</u> and a unique <u>catalogue number</u>. <u>Books</u> can be borrowed
for <u>three weeks</u> and <u>DVDs</u> for <u>one week</u>. <u>Reference-only
items</u> cannot be borrowed. <u>Members</u> log in with a <u>member number</u>
and can place a <u>hold</u> on an <u>item</u> currently on <u>loan</u>.
<u>Librarians</u> can add <u>items</u> to the <u>catalogue</u> and waive a
<u>member</u>'s <u>late fee</u>.

| Noun | Modeling decision |
| --- | --- |
| Library | The system boundary. Its operational responsibilities belong to `Catalog`, `MemberDirectory`, and `CirculationDesk`. |
| Member, librarian | Separate classes with different responsibilities. No shared attributes or operations are specified, so there is no common superclass. |
| Item | An abstract class for shared title and catalogue number. |
| Title, catalogue number, member number | Attributes. `Catalog` enforces unique catalogue numbers and `MemberDirectory` uses the member number for lookup. |
| Book, DVD | Both are `CirculatingItem` objects. The loan period is the only stated behavioral difference, so a field captures it. |
| Three weeks, one week | Loan-period values of 21 and 7 days. |
| Reference-only item | A `ReferenceItem` subclass that does not implement `Borrowable`. |
| Hold | A class that links the requesting member and the item. |
| Loan | A class that links the borrower and the item and records the due date and return status. |
| Catalogue | `Catalog`, responsible for item lookup and registration. |
| Late fee | A monetary balance on `Member`. The specification only requires waiving it, so no separate fee class is needed. |

| Verb phrase | Responsible class and collaborators |
| --- | --- |
| Borrow an item | `CirculationDesk.borrow` accepts a `Member` and a `Borrowable`, checks active loans, calculates the due date from the item's loan period, and records a `Loan`. |
| Log in with a member number | `MemberDirectory.findByNumber` resolves the number to a registered `Member` for the sign-in flow. |
| Place a hold on an item currently on loan | `CirculationDesk.placeHold` looks up the item in `Catalog`, checks that it is borrowable and has an active `Loan`, and stores a new `Hold`. |
| Add a new item to the catalogue | `Librarian.addItem` delegates to `Catalog.addItem`, which checks that the catalogue number is unused. |
| Waive a member's late fee | `Librarian.waiveLateFee` asks the affected `Member` to clear the balance. |

Both item subclasses inherit their title and catalogue number from `Item`.
`Borrowable` expresses the loan capability independently of those attributes.
In particular, the signature of `CirculationDesk.borrow` requires a
`Borrowable`, so a `ReferenceItem` cannot be passed directly.

[Completed library class diagram](library-uml-starter.puml)

## Question 2 · A member places a hold on an item currently on loan

The first pass exposed two gaps. The catalogue could find the item, but the
design had no reliable way to tell if it was still on loan. I added the
circulation desk's loan records and `Loan.isActive()`. Creating a `Hold`
also left it with no owner, so I added an ordered collection of holds per item
to the circulation desk and restarted the walk-through.

1. `MemberDirectory` resolves member number `M104` to a `Member` at sign-in.
   That member requests a hold on catalogue number `B215`.
2. `CirculationDesk.placeHold` asks `Catalog.findItem("B215")` for the item.
   The returned item is a book represented by a `CirculatingItem`, so it
   supports `Borrowable`.
3. `CirculationDesk.isOnLoan` finds the `Loan` for this item whose
   `isActive()` is true. The loan stays active until the borrower returns it,
   even if the due date has passed.
4. `CirculationDesk` creates a `Hold` linking `M104` and `B215` and appends
   it to the ordered holds for this item. `holdsFor` can retrieve the hold
   later when the item is returned.
5. `CirculationDesk.placeHold` returns the recorded `Hold` to its caller for
   confirmation. A missing item, a reference item, or an item without an
   active loan causes the request to be rejected before a hold is stored.

**Who knows whether the item is on loan?** The circulation desk is the source
of truth in this design. It checks the loan records it already maintains for
borrowing and returns. That keeps borrower, due date, and return state together,
but callers must ask the desk. An alternative is to let each
`CirculatingItem` hold its own current `Loan` and answer locally. That makes
lookups direct but requires checkout and return to update the item's loan
reference consistently with any separate loan history.
