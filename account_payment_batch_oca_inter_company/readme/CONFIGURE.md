In the receiving company, the bank journal must be linked to the bank
account used in the payment order.

The outstanding account of the mirror entry is the outstanding
receipts (or payments) account of the first incoming (or outgoing)
payment method of that bank journal which has one; otherwise the
outstanding receipts (or payments) account of the chart of accounts.

In Odoo 18.0, the outstanding account of a payment method is optional.
This module still needs one in the receiving company: the upload is
refused if none is found. The company of the payment order does not need
one.
