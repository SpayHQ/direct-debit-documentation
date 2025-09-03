
-----


### direct-debit-api

------



This implementation contains endpoints to create direct debit with a ***REST API*** that you can directly integrate into your system. if you just want to create direct debit with our GUI you can visit [SPay Home](https://www.spaybusiness.com)

>  :ok_hand: Please note that all endpoints are protected and require merchants to obtain an **api-key** which is to be passed as **SHA-256** encoded string in the request header and a **tag (merchantCode)** field as a request param of the request being sent.


---

### 👉 Create Direct Debit (emandate)

---


To create a direct debit, make an **HTTP POST** request to the endpoint <https://directdebit.spaybusiness.com/api/v1/direct-debit> e.g The sample code shows how this can be done using NodeJs

```javascript
const http = require('http');

const data = JSON.stringify({
  customerAccount: {
    firstName: "john",
    lastName: "does",
    phoneNumber: "08023011456",
    accountNumber: "0590122127",
    accountName: "John Doe",
    bankCode: "058",
    address: "house 28 spay street"
  },
  merchantId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  merchantCode: "TMH_tfzmeu4fnfd8hw4",
  customerEmail: "test@test.com",
  amount: 300,
  startDate: "2024-06-17T08:55:36.957Z",
  endDate: "2024-07-29T08:55:36.957Z",
  narration: "test",
  channel: "API",
  frequency: 1,
  interval: "DAILY",
  duration: 1,
  payeeAddress: "2 my house",
  payeeName: "your organization"
});

const options = {
  hostname: 'https://www.directdebit.spaybusiness.com',
  port: 8080,
  path: '/api/v1/direct-debit?tag=TMH_tfzmeu4fnfd8hw4',
  method: 'POST',
  headers: {
    'api-key': '22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0',
    'Content-Type': 'application/json'
  }
};

const req = http.request(options, (res) => {
  let responseData = '';

  res.on('data', (chunk) => {
    responseData += chunk;
  });

  res.on('end', () => {
    console.log('Response:', JSON.parse(responseData));
  });
});

req.on('error', (e) => {
  console.error(`Problem with request: ${e.message}`);
});

req.write(data);
req.end();

```


#### 💪 Sample Success Response - with status code of 200(ok). Response body:



```Json

{
    "id": "e11c0e10-d152-42ff-9aa2-991de0aeeba9",
    "mandateCode": "0000004/001/0000078552",
    "customerEmail": "test@test.com",
    "merchantCode": "TMH_tfzmeu4fnfd8hw4",
    "type": "EMANDATE",
    "totalAmount": 300,
    "amount": 300,
    "channel": "API",
    "workFlowStatusDescription": "",
    "startDate": "2024-07-17T00:00:00",
    "endDate": "2024-10-29T00:00:00",
    "slug": "jpyipl6hyk",
    "bvn": "",
    "narration": "test",
    "customerId": "97ccba3c-8d6e-4bd6-b8ae-0277f15b95ed",
    "deleted": false,
    "fileExtension": "",
    "fileBase64EncodedString": "",
    "noOfFailedPayment": 0,
    "noSuccessfulPayment": 0,
    "duration": 1,
    "interval": "DAILY",
    "cancelledAt": null,
    "lastSuccessfulPayment": null,
    "dateOfNextDebit": null,
    "workFlowStatus": "",
    "accountNumber": "0160122124",
    "phoneNumber": "08088492993",
    "accountName": "Stan lee",
    "subscriberCode": "EMS/08088492993",
    "meta": null,
    "status": "PROCESSING",
    "createdAt": "2024-06-26T21:02:21.944395297",
    "updatedAt": "2024-06-26T21:02:21.944403606"
}

```

#### 😠 Sample error with the status code of 400 (Bad Request)


```json
{
    "error": {
        "code": "30",
        "message": "Start date must be a present or future date and end date must be after than start date"
    }
}

```

#### ⚡ Request parameter

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | tag | String | This is the user merchant code and it can be gotten from user dashboard e.g TMH_tfzmeu4fnfd8hw4 |

#### ⚡ Request header

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | api-key | String | This is the sha 256 string. Once you are successfully onboarded on direct debit service, a token will be generated to you, convert the token using sha 256 and ensure you include the encrypted sha 256 string while making a request e.g 22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0 |

#### ⚡ Request body

| s/n | Property                    | Data Type | Description                       |
| --- | --------------------------- | --------- | --------------------------------- |
| 1   | customerAccount.firstName   | String    | The first name of the customer e.g John   |
| 2   | customerAccount.lastName    | String    | The last name of the customer e.g Doe    |
| 3   | customerAccount.phoneNumber | String    | The phone number of the customer e.g 08033662251 |
| 4   | customerAccount.accountNumber | String    | The account number of the customer e.g 0182937183|
| 5   | customerAccount.accountName | String    | The account name of the customer e.g John Doe |
| 6   | customerAccount.bankCode    | String    | The bank code of the customer's bank e.g 058 *See list of banks below* [List of Nigerian banks and cbn alloted bank code](#list-of-nigerian-banks-and-cbn-alloted-bank-code) 👇 |
| 7   | customerAccount.address     | String    | The address of the customer       |
| 8   | merchantCode                | String    | You unique code from SPay dashboard          |
| 9  | customerEmail               | String    | The email of the customer         |
| 10  | amount                      | Number    | The amount to be debitted at every debit e.g 100.20    |
| 11  | startDate                   | Date String    | The start date of the debit, * Ensure start date is in the future * |
| 12  | endDate                     | Date String    | The end date of the debit   |
| 13  | narration                   | String    | What is the debit all about? e.g Loan repayment  |
| 14  | channel                     | String    | The channel where the direct debit is being called from. e.g API |
| 15  | frequency                   | Number    | The frequency of the debit. * Ensure it is always 1 *  |
| 16  | interval                    | String    | The interval of the debit. e.g WEEKLY, MONTHLY, YEARLY e.t.c   |
| 17  | duration                    | Number    | How long you want the debit to run e.g 5 means the debit will go five times at the given interval  |
| 18  | payeeAddress                | String    | The address of the payee          |
| 19  | payeeName                   | String    | The name of the payee  |
| 20 | useScheduler | Boolean | This indicates your intention to use our scheduler to make the debit |
| 21 | callBack | String | If you have to use our scheduler to make a debit, ***You need to include a callBack*** When debit is successfully made this callBack will receive the details of the debit |


----

### 👉 Get Direct Debit Status (emandate)

----

To get the status of direct debit previously created, make an **HTTP GET** request to the endpoint <https://directdebit.spaybusiness.com/api/v1/direct-debit/status>
e.g The sample code shows how this can be done using NodeJs

```javascript
const http = require('http');

const options = {
  hostname: 'https://www.directdebit.spaybusiness.com',
  port: 8080,
  path: '/api/v1/direct-debit/status?tag=TMH_tfzmeu4fnfd8hw4&mandate-code=0000004/001/0000076512',
  method: 'GET',
  headers: {
    'api-key': '22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0',
    'Content-Type': 'application/json'
  }
};

const req = http.request(options, (res) => {
  let data = '';

  // A chunk of data has been received.
  res.on('data', (chunk) => {
    data += chunk;
  });

  // The whole response has been received.
  res.on('end', () => {
    console.log('Response:', data);
  });
});

req.on('error', (e) => {
  console.error(`Problem with request: ${e.message}`);
});

// End the request
req.end();


```

#### 💪 Sample Success Response - with status code of 200(ok). Response body:

```json
{
    "id": "faa2241c-eecd-4313-9b53-c912b1434e7c",
    "mandateCode": "0000004/001/0000076512",
    "customerEmail": "test@test.com",
    "merchantCode": "TMH_tfzmeu4fnfd8hw4",
    "type": "EMANDATE",
    "totalAmount": 300,
    "amount": 100,
    "channel": "API",
    "workFlowStatusDescription": "Bank Approved",
    "startDate": "2024-06-29T08:36:41.181748",
    "endDate": "2024-10-29T08:36:41.181748",
    "slug": "adeyouo384738",
    "narration": "This is good",
    "customerAccount": {
   "accountNumber": "0051762787",
   "accountName": "Stan Lee",
    "bvn": "22000000023",
    },
    "duration": 2,
    "interval": "DAILY",
    "phoneNumber": "08088492993",
    "subscriberCode": "EMS/08088492993",
    "status": "SUCCESSFUL",
    "createdAt": "2024-06-13T08:36:41.181748",
    "updatedAt": "2024-06-13T08:36:41.181748"
}

```
#### 😠 Sample error with the status code of 404 (Bad Request)

```json
{
    "error": {
        "code": "25",
        "message": "Direct debit Mandate not found"
    }
}

```

#### ⚡ Request parameter

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | tag | String | This is the user merchant code and it can be gotten from user dashboard e.g TMH_tfzmeu4fnfd8hw4 |
| 2 | mdandate-code | String | mandate code of the previously created direct debit e.g 0000004/001/0000076512 *An incorrect mandate code will throw 404 Not Found error*

#### ⚡ Request header

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | api-key | String | This is the sha 256 string. Once you are successfully onboarded on direct debit service, a token will be generated to you, convert the token using sha 256 and ensure you include the encrypted sha 256 string while making a request e.g 22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0 |

----

### 👉 Get Direct Debit by slug (emandate)

----


When a direct debit is created, a unique field (slug) is attached to every mandate created and this can be used to query the direct debit.

To get a direct debit by slug, make an **HTTP GET** request to the endpoint <https://directdebit.spaybusiness.com/api/v1/direct-debit/${slug}> replacing {$slug} with the slug of the direct debit being queried
e.g The sample code shows how this can be done using NodeJs


```javascript
const http = require('http');

const options = {
  hostname: 'https://www.directdebit.spaybusiness.com',
  port: 8080,
  path: '/api/v1/direct-debit/jpyipl6hyk?tag=TMH_tfzmeu4fnfd8hw4',
  method: 'GET',
  headers: {
    'api-key': '22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0',
    'Content-Type': 'application/json'
  }
};

const req = http.request(options, (res) => {
  let data = '';

  // A chunk of data has been received.
  res.on('data', (chunk) => {
    data += chunk;
  });

  // The whole response has been received.
  res.on('end', () => {
    console.log('Response:', data);
  });
});

req.on('error', (e) => {
  console.error(`Problem with request: ${e.message}`);
});

// End the request
req.end();


```

#### 💪 Sample Success Response - with status code of 200(ok). Response body:

---

```Json

{
    "id": "e11c0e10-d152-42ff-9aa2-991de0aeeba9",
    "mandateCode": "0000004/001/0000078552",
    "customerEmail": "test@test.com",
    "merchantCode": "TMH_tfzmeu4fnfd8hw4",
    "type": "EMANDATE",
    "totalAmount": 300,
    "amount": 300,
    "channel": "API",
    "workFlowStatusDescription": "",
    "startDate": "2024-07-17T00:00:00",
    "endDate": "2024-10-29T00:00:00",
    "slug": "jpyipl6hyk",
    "bvn": "",
    "narration": "test",
    "customerId": "97ccba3c-8d6e-4bd6-b8ae-0277f15b95ed",
    "deleted": false,
    "fileExtension": "",
    "fileBase64EncodedString": "",
    "noOfFailedPayment": 0,
    "noSuccessfulPayment": 0,
    "duration": 1,
    "interval": "DAILY",
    "cancelledAt": null,
    "lastSuccessfulPayment": null,
    "dateOfNextDebit": null,
    "workFlowStatus": "",
    "accountNumber": "0160122124",
    "phoneNumber": "08088492993",
    "accountName": "Stan lee",
    "subscriberCode": "EMS/08088492993",
    "meta": null,
    "status": "SUCCESSFUL",
    "createdAt": "2024-06-26T21:02:21.944395297",
    "updatedAt": "2024-06-26T21:02:21.944403606"
}

```

#### 😠 Sample error with the status code of 404 (Bad Request)

---

```json
{
    "error": {
        "code": "25",
        "message": "Direct debit Mandate not found"
    }
}

```

#### ⚡ Request parameter

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | tag | String | This is the user merchant code and it can be gotten from user dashboard e.g TMH_tfzmeu4fnfd8hw4 |

#### ⚡ Request header

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | api-key | String | This is the sha 256 string. Once you are successfully onboarded on direct debit service, a token will be generated to you, convert the token using sha 256 and ensure you include the encrypted sha 256 string while making a request e.g 22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0 |


----

### 👉 Get All Direct Debit (emandate)

----


You can fetch all direct debit (emandate) created so far on our system.

To get all direct debit, make an **HTTP GET** request to the endpoint <https://directdebit.spaybusiness.com/api/v1/direct-debit?tag=TMH_tfzmeu4fnfd8hw4&merchant-code=TMH_tfzmeu4fnfd8hw4&limit=10&offset=0>
e.g The sample code shows how this can be done using NodeJs


```javascript
const http = require('http');

const options = {
  hostname: 'https://www.directdebit.spaybusiness.com',
  port: 8080,
  path: '/api/v1/direct-debit?tag=TMH_tfzmeu4fnfd8hw4&merchant-code=TMH_tfzmeu4fnfd8hw4&limit=10&offset=0,
  method: 'GET',
  headers: {
    'api-key': '22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0',
    'Content-Type': 'application/json'
  }
};

const req = http.request(options, (res) => {
  let data = '';

  // A chunk of data has been received.
  res.on('data', (chunk) => {
    data += chunk;
  });

  // The whole response has been received.
  res.on('end', () => {
    console.log('Response:', data);
  });
});

req.on('error', (e) => {
  console.error(`Problem with request: ${e.message}`);
});

// End the request
req.end();


```

#### 💪 Sample Success Response - with status code of 200(ok). Response body:

---

```Json

"content":[
  {
    "id": "e11c0e10-d152-42ff-9aa2-991de0aeeba9",
    "mandateCode": "0000004/001/0000078552",
    "customerEmail": "test@test.com",
    "merchantCode": "TMH_tfzmeu4fnfd8hw4",
    "type": "EMANDATE",
    "totalAmount": 300,
    "amount": 300,
    "channel": "API",
    "workFlowStatusDescription": "",
    "startDate": "2024-07-17T00:00:00",
    "endDate": "2024-10-29T00:00:00",
    "slug": "jpyipl6hyk",
    "bvn": "",
    "narration": "test",
    "customerId": "97ccba3c-8d6e-4bd6-b8ae-0277f15b95ed",
    "deleted": false,
    "fileExtension": "",
    "fileBase64EncodedString": "",
    "noOfFailedPayment": 0,
    "noSuccessfulPayment": 0,
    "duration": 1,
    "interval": "DAILY",
    "cancelledAt": null,
    "lastSuccessfulPayment": null,
    "dateOfNextDebit": null,
    "workFlowStatus": "",
    "accountNumber": "0160122124",
    "phoneNumber": "08088492993",
    "accountName": "Stan lee",
    "subscriberCode": "EMS/08088492993",
    "meta": null,
    "status": "SUCCESSFUL",
    "createdAt": "2024-06-26T21:02:21.944395297",
    "updatedAt": "2024-06-26T21:02:21.944403606"
  }
],
"count": 1,
"total": 1,
"last": true

```

#### ⚡ Request parameter

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | tag | String | This is the user merchant code and it can be gotten from user dashboard e.g TMH_tfzmeu4fnfd8hw4 |
| 2 | merchant-code | string | Same as tag and it can be gotten from user dashboard e.g TMH_tfzmeu4fnfd8hw4 |
| 3 | limit | number | shows the amount of data to be fetched e. 10 will fetch 10 direct debit emandate  |
| 4 | offset | number | The starting point of each fetch e.g 10 will start fetching from the 10th record

#### ⚡ Request header

| s/n | Property | Data Type | Description
| --- | --- | --- | --- |
| 1 | api-key | String | This is the sha 256 string. Once you are successfully onboarded on direct debit service, a token will be generated to you, convert the token using sha 256 and ensure you include the encrypted sha 256 string while making a request e.g 22374f148255681d61c8cfd9b1c494f4019bb379f0e11df793fc9d5e2456aad0 |


----

### 💁 List of Nigerian Banks and CBN alloted bank code

----

| s/n | name | code |
| --- | --- | --- |
| 1 | Access Bank Nigeria Plc | 044 |
| 2  | Diamond Bank Plc | 063  |
| 3  | Ecobank Nigeria                | 050  |
| 4  | Enterprise Bank Plc            | 084  |
| 5  | Fidelity Bank Plc              | 070  |
| 6  | First Bank of Nigeria Plc      | 011  |
| 7  | First City Monument Bank       | 214  |
| 8  | Guaranty Trust Bank Plc        | 058  |
| 9  | Heritage Banking Company Ltd   | 030  |
| 10 | Jaiz Bank                      | 301  |
| 11 | Keystone Bank Ltd              | 082  |
| 12 | Mainstreet Bank Plc            | 014  |
| 13 | Skye Bank Plc                  | 076  |
| 14 | Stanbic IBTC Plc               | 039  |
| 15 | Sterling Bank Plc              | 232  |
| 16 | Union Bank Nigeria Plc         | 032  |
| 17 | United Bank for Africa Plc     | 033  |
| 18 | Unity Bank Plc                 | 215  |
| 19 | WEMA Bank Plc                  | 035  |
| 20 | Zenith Bank International      | 057  |
