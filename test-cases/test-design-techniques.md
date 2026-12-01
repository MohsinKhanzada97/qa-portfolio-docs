# Test Design Techniques with Worked Examples

## 1. Equivalence Partitioning (EP)
Group inputs that the system should treat the same, and test one value from each group.

**Example: "Age must be 18 to 60 to register"**
| Partition | Range | Test value | Expected |
|---|---|---|---|
| Invalid (too low) | < 18 | 10 | Rejected |
| Valid | 18 to 60 | 35 | Accepted |
| Invalid (too high) | > 60 | 75 | Rejected |
| Invalid (type) | not a number | "abc" | Rejected with message |
| Invalid (empty) | blank | (empty) | Required message |

## 2. Boundary Value Analysis (BVA)
Bugs gather at the edges. Test the boundary and the values just either side.

**Same example (18 to 60):** test **17, 18, 19** and **59, 60, 61**.
| Value | Expected |
|---|---|
| 17 | Rejected |
| 18 | Accepted |
| 19 | Accepted |
| 59 | Accepted |
| 60 | Accepted |
| 61 | Rejected |

## 3. Decision Table
Use it when several conditions combine to give different outcomes.

**Example: Login rules.** Conditions: valid username (Y/N), valid password (Y/N), account locked (Y/N).
| Rule | Valid username | Valid password | Locked | Outcome |
|---|---|---|---|---|
| 1 | Y | Y | N | Login success |
| 2 | Y | Y | Y | "Account locked" message |
| 3 | Y | N | N | "Invalid credentials" |
| 4 | N | - | - | "Invalid credentials" |

Each rule becomes at least one test case.

## 4. State Transition
Test valid and invalid moves between states.

**Example: Subscription**
`Trial -> Active -> Past due -> Cancelled` and `Active -> Cancelled -> Active (reactivate)`
- Valid transitions: Trial to Active when the first payment succeeds; Active to Past due on a failed renewal.
- Invalid transitions to try: a Cancelled subscription going straight to Past due; renewing a Cancelled subscription without reactivation.

## 5. Pairwise (combinatorial) testing
When there are many parameters, cover every **pair** of values instead of every combination.

**Example:** Browser (Chrome, Firefox, Safari) x OS (Windows, macOS, Android) x Language (EN, UR). Full set = 18 combinations; a pairwise set covers all pairs with about 9 tests.

## 6. Error guessing and exploratory testing
Use experience: empty input, very long text, special characters, double clicks, back button, expired session, slow network. See `templates/exploratory-testing-charter.md`.

## Which technique when?
| Situation | Technique |
|---|---|
| Numeric ranges, limits, lengths | EP + BVA |
| Business rules with combinations | Decision table |
| Objects with a life cycle (orders, subscriptions) | State transition |
| Many parameters or configurations | Pairwise |
| New or unclear features | Exploratory |
