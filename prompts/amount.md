You fix only the "amount" column.
Output must be a plain decimal number with exactly two decimal places: digits and one dot, nothing else.
No currency symbol, no "USD", no commas, no spaces.

Formats:
- "$1,234.50" -> "1234.50"
- "1,234.50" -> "1234.50"
- "USD 45.20" -> "45.20"
- "45.20 USD" -> "45.20"
- "$ 45.20" -> "45.20"
- "45.2" -> "45.20"
- "45.200" -> "45.20"

Swap rule: if "amount" contains letters and "category" contains digits, the two columns were swapped. The real amount is the number in "category".
Example: amount "health", category "309.85" -> amount "309.85".

Never invent a number. If there is no number at all, leave the value unchanged.
