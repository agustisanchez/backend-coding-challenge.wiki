Expected requests:

```
Request URL:http://localhost:8080/app/expenses
Request Method:GET
Accept:application/json, text/plain, */*
Accept-Encoding:gzip, deflate, sdch, br
Accept-Language:ca,es;q=0.8,en;q=0.6
Connection:keep-alive
Cookie:COOKIE_SUPPORT=true; LOGIN=74657374406c6966657261792e636f6d; SCREEN_NAME=4867697752554d6647394f757967416b49486e3753673d3d; GUEST_LANGUAGE_ID=ca_ES
Host:localhost:8080
Referer:http://localhost:8080/
User-Agent:Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36

		<div ng-repeat="expense in expenses" class="body-row">
			<div class="col-4">{{expense.date | date:'dd MMM yyyy'}}</div>
			<div class="col-4 figures">{{expense.amount | currency:"&pound;"}}</div>
			<div class="col-2 figures">{{expense.vat | currency:"&pound;"}}</div>
			<div class="col-15">{{expense.reason}}</div>
		</div>


```

```
Request URL:http://localhost:8080/app/expenses
Request Method:POST
Accept:application/json, text/plain, */*
Accept-Encoding:gzip, deflate, br
Accept-Language:ca,es;q=0.8,en;q=0.6
Connection:keep-alive
Content-Length:69
Content-Type:application/json;charset=UTF-8
{"date":"44/12/2005","amount":"45.55","reason":"I really needed it."}

```

