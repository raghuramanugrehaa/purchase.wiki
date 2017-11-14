**# micro-service API endpoint details and request and response payloads**

 GET :- LIST OF ALL BILLS OF A COMPANY 
          http://13.126.134.204:4000/purchaseb/:COMPANYID/bill

 GET :- DETAILS OF A SINGLE BILL
          http://13.126.134.204:4000/purchaseb/:COMPANYID/bill/:BILLID
 
 GET :-  GET DETAILS OF DEPENDENCIES (SUPPLIER ,TAX ,JOBS,ACCOUNTS )
        http://13.126.134.204:4000/purchase/dependencies/:COMPANYID/

 POST :- USED TO UPDATE/CREATE A NEW BILL 
        http://13.126.134.204:4000/purchaseb/:COMPANYID/bill