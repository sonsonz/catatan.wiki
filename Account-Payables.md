
## Query pengecekan untuk a/p

- Debit 
```mysql
select sum(credit) as amount from gl_voucher where item_coa like '200010' and (voucher_date >= '2015-11-01' and voucher_date <= '2015-11-30')
```

- Credit
```mysql        select
            sum( round( ( ((invoice.price*invoice.quantity)-((invoice.price*invoice.quantity)*(invoice.discount/100))) + (((invoice.price*invoice.quantity)-((invoice.price*invoice.quantity)*(invoice.discount/100)))*(inv.tax/100)) ) * 100 ,0) / 100 ) as total
        from
            bo_pi inv
            inner join bo_pi_detail invoice on invoice.pi_no = inv.pi_no
        where
            inv.pi_date >= '2015-11-01' and inv.pi_date <= '2015-11-30'
```

- Pengecekan alokasi account payables
```mysql
select
	vc.credit,ap.amount,(vc.credit-ifnull(ap.amount,0)) as balance,vc.voucher_no,vc.voucher_date,vc.ap_dp_no
from
	gl_voucher vc
	left join (select sum(amount) as amount,ap_dp_no from ap group by ap_dp_no) ap on ap.ap_dp_no = vc.ap_dp_no
where
	vc.item_coa like '200010' and (vc.voucher_date >= '2015-03-01' and vc.voucher_date <= '2015-11-30')
having balance != '0'
```
