- Netting is supported on outbound payment orders only. Inbound orders (direct
  debit, bills of exchange) would mostly reuse the outbound code with flipped
  signs, with four complications:
  - on upload, SEPA direct debit updates the last debit date and expires the
    one-off mandates of every line, net-zero groups included: a one-off mandate
    would be used without any debit;
  - a mandate is required on every direct debit line, payable lines included,
    and the mandate is a grouping key: an invoice mandate different from the
    partner's default one prevents netting;
  - the "no debit before maturity" option refuses vendor bills not yet due;
  - on an accepted bill of exchange, the paper amount differs from the netted
    amount.
