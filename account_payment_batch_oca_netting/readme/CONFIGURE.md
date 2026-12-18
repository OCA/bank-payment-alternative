On an outbound payment method line used for payment orders, check **Group
Transactions in Payment Orders** and **Netting**: without grouping, a negative
line would always be alone in its transfer and refused. Payment method lines
without **Netting** keep the standard behaviour.

An order on a netting payment method line becomes a netting order when it is
confirmed with at least one negative line. It stays one until it is set back to
draft, even if the payment method line is unchecked meanwhile. An order
confirmed without negative line keeps the standard behaviour.

In a netting order, payment lines are grouped without the account of their
journal items. The lines of a transfer group with a negative line take one date:
the scheduled date if the order uses a fixed date, the earliest due date of its
positive lines if it uses due dates, today otherwise; never a past date. The
other transfer groups keep the standard date. On a netting payment method line,
confirming an order that uses due dates and has a negative line opens a dialog
recalling that netted transfers are paid at the earliest due date of their
vendor bills.
