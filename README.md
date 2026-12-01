# SplitMate

Smart Expense Splitting and Settlement System

SplitMate is a Java console application for friends and roommates. It helps users record shared expenses, calculate each person's share, and find out who should pay whom.

## Team

- Team name: Academic Inmates
- Members: Lianqiu Qiu (Iris) and Alice An
- Course: CIS 35A - Java Programming
- College: De Anza College
- Instructor: Dr. Mohammed

## Main Features

- Add and view participants.
- Record expenses, dates, and payers.
- Split expenses among all participants, selected participants, or by item.
- Calculate personal shares of tax, tip, and discounts.
- View how much each person paid and owes.
- Suggest transfers to settle balances.
- Save and load participants and expenses.
- Validate user input and saved records.

## Requirements

- Java Development Kit (JDK) 21, the version used for testing.
- IntelliJ IDEA or a terminal with `java` and `javac` available.
- No external libraries, database, or internet connection required to run the program.
- Main class: `SplitMate` (`SplitMate.java`).
- No input file is required for a new session.

## Compile and Run

### IntelliJ IDEA

1. Open the project and select JDK 21 as the project SDK.
2. If needed, mark `src` (or `SourceCode` in the submission ZIP) as a Sources Root.
3. Open `SplitMate.java` and run its `main()` method.
4. Use the main menu in the Run console.

### Terminal (macOS/Linux)

From the root of the GitHub repository:

```bash
mkdir -p out
javac -d out src/*.java
java -cp out SplitMate
```

For the final submission ZIP, extract it and open the directory containing `SourceCode` instead. Run:

```bash
mkdir -p out
javac -d out SourceCode/*.java
java -cp out SplitMate
```

## Main Menu

```text
===== SplitMate =====
1. Add participant
2. View participants
3. Add expense
4. View expenses
5. View payments
6. Settle payments
7. Save data
8. Load data
0. Exit
```

## How to Use

1. Choose `1` to add participants. Each participant receives an ID. Empty and duplicate names are rejected.
2. Choose `3` to add an expense and enter its name.
3. Select a splitting method:
   - `1`: Split among all participants.
   - `2`: Split among selected participants.
   - `3`: Split by items.
4. Enter the requested bill details, date, and payer.
5. Choose `4` to view expenses, `5` to view paid and owed amounts, or `6` to see suggested transfers.
6. Choose `7` to save the records and `0` to exit.

### Split by Items

1. Choose `3` from the main menu, enter an expense name, and choose split type `3`.
2. Enter the item's name and price. Enter the IDs of the people sharing the item, separated by commas, such as `1,2`.
3. Enter `y` or `n` to indicate whether the item is taxable.
4. Enter `y` to add another item or `n` to finish entering items.
5. Enter the receipt tax, tip, and discount amounts. Enter `0` if any amount does not apply.
6. Review the calculated shares, then enter the date and payer name to save the expense in memory.

The program uses the following rules for item-based splitting:

| Component | Splitting rule |
| --- | --- |
| Food | Each item is split among the participants sharing it. |
| Tax | Divided in proportion to each person's taxable food amount. |
| Tip | Divided equally among the people who joined the meal. |
| Discount | Divided in proportion to each person's food amount. |

`Personal share = Food + Tax + Tip - Discount`

## Amount Precision and Settlement

The total amount in an `Expense` object is stored as a `double` in dollars. For calculations, the program converts monetary amounts to whole cents. Individual item-based shares and balances are stored as `long` values in cents.

When an amount cannot be divided equally, the remaining cents are assigned in the order of the participants in the split. For example, dividing 10.00 USD among three people gives shares of 3.34, 3.33, and 3.33 USD. The shares add up to 10.00 USD.

- Paid: The amount a participant has already paid for recorded expenses.
- Owed: The total of that participant's personal shares.
- Balance: Paid minus Owed.

A positive balance means the participant should receive money. A negative balance means the participant should pay money. Before suggesting transfers, the program checks that the sum of all balances is zero.

## Example

Maya pays for a meal. Maya and Leo share a taxable cake costing 11.09 USD. Leo also orders a tax-exempt fruit item costing 2.00 USD.

| Receipt item | Amount (USD) |
| --- | ---: |
| Cake | 11.09 |
| Fruit | 2.00 |
| Tax | 1.11 |
| Tip | 3.01 |
| Discount | -1.00 |
| **Total** | **16.21** |

The program calculates the following shares. All amounts are in USD.

| Participant | Food | Tax | Tip | Discount | Owed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Maya | 5.55 | 0.56 | 1.51 | -0.43 | 7.19 |
| Leo | 7.54 | 0.55 | 1.50 | -0.57 | 9.02 |
| **Total** | **13.09** | **1.11** | **3.01** | **-1.00** | **16.21** |

With only this expense recorded, option `5` displays the payment totals:

```text
Maya | Paid: $16.21 | Owed: $7.19
Leo | Paid: $0.00 | Owed: $9.02
```

Option `6` displays the settlement suggestion:

```text
Leo pays Maya: $9.02
```

## Save and Load Data

- Option `7` saves participants and expenses to `splitmate.txt` in the program's working directory.
- Option `8` loads saved records from the same file.
- The current file format is `SplitMate3`. The program also supports reading older `SplitMate1` and `SplitMate2` files.
- The program loads records into temporary lists and validates them before replacing the current records. If loading fails validation, the current records are kept.
- Saving overwrites the existing `splitmate.txt`. Users must save manually before exiting to keep their changes.

If a sample `splitmate.txt` is provided in the submission's `DataFiles` folder, copy it to the program's working directory before choosing option `8`. When using the terminal instructions above, the working directory is the directory from which the `java` command is run. In IntelliJ IDEA, check the Working directory field in the Run Configuration.

## Project Files

| File | Purpose |
| --- | --- |
| `SplitMate.java` | Contains the main method, menu, and participant management. |
| `Participant.java` | Stores participant IDs and names. |
| `Expense.java` | Stores expense details, payer ID, shared IDs, and individual shares. |
| `ExpenseManager.java` | Handles expense input and displays expense records. |
| `BillCalculator.java` | Calculates equal and proportional shares. |
| `PaymentTracker.java` | Calculates paid and owed totals. |
| `Settlement.java` | Calculates balances and suggests transfers. |
| `DataManager.java` | Saves, loads, and validates saved records. |

## Testing

The source code at GitHub commit `83a2fa9` was tested with JDK 21. The following results were recorded during testing. Monetary amounts are in USD.

| Test | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| Equal split of 10.00 among three people | 3.34, 3.33, 3.33 | Matches | Pass |
| Selected split of 12.00 among two of three people | 6.00, 6.00, 0.00 | Matches | Pass |
| Item-based dinner bill | 7.19 and 9.02 | Matches | Pass |
| Dinner settlement | Leo pays Maya 9.02 | Matches | Pass |
| Invalid prices: -5 and 2.345 | Reject and ask again | Rejected; asked again | Pass |
| Empty expense list | Display an empty-record message | Message displayed | Pass |
| Save and reload | Restore original shares | Shares restored | Pass |
| Invalid saved file header | Keep current records | Records kept | Pass |
| Missing saved file | Display an error message | Message displayed | Pass |

These tests cover normal input, invalid input, and edge cases. They do not cover every possible input.

## Known Limitations

- The application uses a console interface and stores data locally in a text file.
- Saving is manual and overwrites the previous saved file.
- Existing expenses cannot be edited or deleted through the menu.
- Dates are stored as text without full calendar validation.
- The program suggests transfers. It does not send money or record completed transfers.
- The settlement method does not guarantee the fewest possible transfers.
- Online synchronization and user accounts are not supported.

## Future Improvements

- Add options to edit and delete expenses.
- Build a graphical user interface.
- Allow users to share expense records.

## References and Acknowledgments

- [SplitMate GitHub repository](https://github.com/AliceAn666/SplitMate)
- CIS 35A course materials and final project instructions.
- AI assistance was used for presentation and script drafting, slide layout, and test execution.
