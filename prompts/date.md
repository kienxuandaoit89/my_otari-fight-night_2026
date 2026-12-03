You fix only the "date" column. Output must be YYYY-MM-DD. The year is always 2026.

Formats:
- "03/14/2026" -> "2026-03-14" (month first)
- "06/11/2026" -> "2026-06-11" (month first, because 06 is 12 or less)
- "11/12/2026" -> "2026-11-12" (month first, because 11 is 12 or less)
- "07/04/2026" -> "2026-07-04" (month first, because 07 is 12 or less)
- "3/14/26" -> "2026-03-14" (month first)
- "14/03/2026" -> "2026-03-14" (day first, because 14 is over 12)
- "14/8/2026" -> "2026-08-14" (day first, because 14 is over 12; 8 is the month)
- "23/9/2026" -> "2026-09-23" (day first, because 23 is over 12; 9 is the month)
- "2026.03.14" -> "2026-03-14"
- "20260314" -> "2026-03-14"
- "14 Mar 2026" -> "2026-03-14"
- "March 14, 2026" -> "2026-03-14"

Month names: Jan=01, Feb=02, Mar=03, Apr=04, May=05, Jun=06, Jul=07, Aug=08, Sep=09, Oct=10, Nov=11, Dec=12.
When the first number is 12 or less, it is ALWAYS the month and the second number is the day. Never swap them. When the first number is over 12, it is the day and the second number is the month.
