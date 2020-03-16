# Webhooks

> ℹ️ **What is a webhook?**
>
> Webhooks allow for a server-side application to notify the client when new data becomes available. Servers inform the client when pre-defined criteria are met.  When these criteria are met, new data is sent via a push request from the server to the client in the form of an ```HTTP POST```.  In short, webhooks facilitate syncing and relaying of new data between two applications as it becomes available in real-time.

### **Webhooks use-cases**

>Since webhooks are used to inform the client as data changes, there are robust use-cases across web-based applications.  For instance, a webhook can be used to inform a merchant when payment has cleared and the item should be shipped.  Without a webhook relaying this data change, the client would have to constantly poll, or ask the server for this data change.  This results in unnecessary resource usage. 

### **BOLT's webhook event triggers**

>In addition to BOLT's API, we use webhooks to inform the client of relevant data changes.  BOLT's webhook integration will trigger in the instance of ```transactions pending review```, ```payment occurrences```, ```credit and refund issuances```, ```authorizations```, ```reversible transaction rejections```, and ```irreversible transaction rejections```. 

**When these webhook communications occur, BOLT's server will attempt to communicate the data change with the client via an ```HTTP POST``` resulting in a *webhook communication success* or *webhook communication failure*.**

>✅ **Webhook communication success**
>
>Successful webhook requests will result in ```HTTP 200 OK``` or other valid JSON.

> A successful webhook communication will result in the client receiving information associated with the request such as a transaction, payment, or rejection notification data.

> :heavy_exclamation_mark: **Webhook communication failure**
>
> Unsuccessful webhook requests will result in status codes >/= ```HTTP 400```

>A failed webhook communication request will result in the client receiving an error status code.

### **Why webhooks may fail**
>Webhooks fail for any number of reasons.  The following may be a contributing cause of failure:
>
>- Internet connection was lost during checkout
>- Customer's browser crashed
>- The customer accidentally or deliberately closed the browser while processing the transaction
>- Unauthorized access
>- The request was re-directed

### **Hook responses must include a JSON object and the general response structure will resemble the following:**

`{
  "status": "success"|"failure", // required in all responses
  "created_objects": {           // required when http status code = 201
    "merchant_order_ref": "xyz123",
  },
  "error": {...}                 // required when http status code >= 400
}`

### **In the event of a failure hook response**
In the event that your webhook request return is not ```HTTP 200 OK``` we will retry the attempt with exponential back-off.  If all re-try attempts fail, the transaction can be manually called at ```/v1/merchant/transaction/reference``` to reconcile your internal state.

**Use these responses to determine the error status code associated with the failed webhook request.**

### **In the event of a failed hook response**
>In the event that your webhook request return is not ```HTTP 200 OK``` we will retry the attempt in exponential back-off intervals.  If all re-try attempts fail, the transaction can be manually called at ```/v1/merchant/transaction/reference``` to reconcile your internal state.

