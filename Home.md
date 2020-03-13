# Webhooks

> ℹ️ **What is a webhook?**
>
> Webhooks provide a mechanism by which a server-side application can notify the client when a new event occurs. BOLT's servers inform the client when pre-defined criteria are met. When these criteria are met, new data is sent via a push request from the server.

### **BOLT's webhook event triggers**

BOLT's webhook integration will trigger in the instance of ```transactions pending review```, ```payment occurrences```, ```credit and refund issuances```, ```authorizations```, ```reversible transaction rejections```, and ```irreversible transaction rejections```. 

### **How are webhooks used?**

Webhooks are client-server communication relationships where hook authorization exists. Authorization is made possible through API Key exchanges associated with your BOLT account, resulting in a communication success or failure.

>✅ **Webhook communication success**
>
>Successful webhook requests will result in ```HTTP 200 OK``` or other valid JSON.

A successful webhook communication will result in the client receiving information associated with the request such as a transaction, payment, or rejection notification.

> :heavy_exclamation_mark: **Webhook communication failure**
>
> Unsuccessful webhook requests will result in status codes >/= ```HTTP 400```

A failed webhook communication request will result in the client receiving an error status code.

### **Why webhooks may fail**
Webhooks fail for any number of reasons.  The following may be a contributing cause of failure:

- Internet connection was lost during checkout
- Customer's browser crashed
- The customer accidentally or deliberately closed the browser while processing the transaction.
- Unauthorized access
- The request was re-directed

#### **Hook responses must include a JSON object and the general response structure will resemble the following:**

`{
  "status": "success"|"failure", // required in all responses
  "created_objects": {           // required when http status code = 201
    "merchant_order_ref": "xyz123",
  },
  "error": {...}                 // required when http status code >= 400
}`

### **In the event of a failure hook response**
In the event that your webhook request return is not ```HTTP 200 OK``` we will retry the attempt with exponential back-off.  If all re-try attempts fail, the transaction can be manually called at ```/v1/merchant/transaction/reference``` to reconcile your internal state.

