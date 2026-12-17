On an outbound payment method line used for payment orders, check **Netting**.
Payment method lines without this option keep the standard behaviour.

An order on a netting payment method line becomes a netting order when it is
confirmed with at least one negative line. It stays one until it is set back to
draft, even if the payment method line is unchecked meanwhile. An order
confirmed without negative line keeps the standard behaviour.

In a netting order, payment lines are grouped without the account of their
journal items. The lines of a transfer group with a negative line take the date
of the order: the scheduled date if the order uses a fixed date, today
otherwise. The other transfer groups keep the standard date.
