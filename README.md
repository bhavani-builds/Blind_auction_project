# 🤫 Blind Auction

A simple command-line blind auction program written in Python. Each bidder secretly enters their name and bid amount, and the program reveals only the winner and their winning bid at the end — no one can see what others bid.

## How It Works

1. The program displays an ASCII art logo on startup.
2. Each bidder is prompted to enter their **name** and **bid amount**.
3. After each bid, the program asks if there are other bidders.
   - Type **`yes`** to clear the screen (keeping the next bid private) and continue.
   - Type **`no`** to end the auction and reveal the winner.
4. The bidder with the highest bid is declared the winner.

## Example

```
What is your name?: Angela
What is your bid?: $250
Are there any other bidders? Type 'yes or 'no'.
yes

What is your name?: Brian
What is your bid?: $200
Are there any other bidders? Type 'yes or 'no'.
no

The winner is Angela with a bid of $250
```

## Requirements

- Python 3.x
- An `art.py` file in the same directory, containing a `logo` variable (ASCII art string) imported by the main script.

## Project Structure

```
blind-auction/
├── art.py          # Contains the ASCII art logo
└── main.py         # Main program logic
```

## Running the Program

```bash
python main.py
```

## Code Overview

- **`find_highest_bidder(bidding_record)`** — Takes a dictionary of `{name: bid_amount}` pairs, finds the highest bid, and prints the winner.
- **Main loop** — Collects bids into a dictionary (`bids`) and repeats until the user signals there are no more bidders.

## Notes / Possible Improvements

- Bidder names that repeat will overwrite the previous bid for that name (dictionary keys are unique).
- No input validation yet — entering non-numeric text for the bid will raise an error.
- Could be extended with try/except for safer input handling, or a GUI/web version.

## Author

[bhavani-builds](https://github.com/bhavani-builds)
