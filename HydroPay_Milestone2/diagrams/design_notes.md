# HydroPay Design Notes

Architecture (prototype): Browser user → HTML/CSS/JavaScript interface → localStorage sample bill records → dashboard / bill table / usage estimator / payment demo / CSV export.

Production target: Customer/Admin UI → secure API → utility account and billing database + meter data service → official tariff engine → payment provider → verified payment callback → ledger and receipt.

Customer flow: Review account → view bill → check usage → pay through authorized gateway → server verifies transaction → receipt/status update.

Usage flow: Previous reading + current reading → validate current >= previous → usage = difference in kL → official tariff/slab rules → bill estimate.

Entities: CustomerAccount, MeterReading, Bill, Payment, Tariff.
