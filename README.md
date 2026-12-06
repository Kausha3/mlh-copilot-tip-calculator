# MLH Copilot Tip Calculator

A small app built with GitHub Copilot Free for Global Hack Week: Open Source Week. Open `index.html` in a browser. It has no dependencies, external assets or network calls.

Inputs: bill amount, tip percentage and number of people. Outputs: tip amount, total bill and amount per person. The form rejects blank inputs and invalid values.

Browser checks performed:
- $100 bill, 20% tip, 4 people: $20 tip, $120 total, $30 per person.
- 0 people: validation message, results hidden.
- Blank bill: validation message, results hidden.

The code was generated in a real GitHub Copilot Free conversation, then run and checked locally. No paid plan or paid API was used.
