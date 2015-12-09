
## query pengecekan untuk a/p
` select`
 	`vc.credit,ap.amount,(vc.credit-ifnull(ap.amount,0)) as balance,vc.voucher_no,vc.voucher_date,vc.ap_dp_no`
 `from`
 	`gl_voucher vc`
 	`left join (select sum(amount) as amount,ap_dp_no from ap group by ap_dp_no) ap on ap.ap_dp_no = vc.ap_dp_no`
 `where`
 	`vc.item_coa like '200010' and (vc.voucher_date >= '2015-03-01' and vc.voucher_date <= '2015-11-30')`
 `having balance != '0'`