**# micro-service API endpoint details and request and response payloads**

GET:- USED TO GET ALL DETAILS OF ORDERS OF A COMPANY 
        http://13.126.134.204:4000/purchase/:COMPANYID/order

GET:- USED TO GET DETAILS OF A SINGLE ORDER 
         http://13.126.134.204:4000/purchase/:COMPANYID/order/:ORDERID

GET:- USED TO GET ADDITIONAL DEPENDENCIES 
       http://13.126.134.204:4000/purchase/dependencies/:COMPANYID/

POST:-USED TO EDIT OR CREATE NEW ORDER
     http://13.126.134.204:4000/purchase/:COMPANYID/order