curl -d "buyer_u_id=15&seller_u_id=17&negotiation=hi" http://localhost:8001/api/v1/transaction/create | less

curl -d "buyer_u_id=15&greeting=hi&detail=detials&company_name=twitter" http://localhost:8001/api/v1/application/create | less



curl -d "authenticator=4wtFRdrOQFheonNtlBn121UhujTYn42z1WPPHkmm5MU_3D&title=title&details=details" http://localhost:8002/api/v1/note/create | less



 <pre class="exception_value">&lt;urlopen error [Errno 111] Connection refused&gt;</pre>
100 73114    0 73026  100    88   1787      2  0:00:44  0:00:40  0:00:04  1787
curl: (23) Failed writing body (702 != 7098)

