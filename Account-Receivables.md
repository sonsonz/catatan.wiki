## Query

- Debit
```mysql
select sum(amount) as amount from ar_deposit where paymenttypes_name like 'City Ledger' and (ar_dp_date >= '2015-11-28' and ar_dp_date <= '2015-11-30')
```

- Credit
```mysql
select sum(debit) as amount from gl_voucher where item_coa like '110010' and (voucher_date >= '2015-11-01' and voucher_date <= '2015-11-30')
```