This procedure creates the UI and integration for Stripe's Apple Pay, Google Pay, and Pay Now buttons.

<img src="https://user-images.githubusercontent.com/8395862/153504423-800f4253-3d05-4ece-81ed-5f61db829271.png" width="50%">

Notes:

1. Select a donation amount on the UI, or pass a donation amount. Behind the scenes, the Vue UI code makes an Async request to `/api/checkout/create-checkout-session` endpoint. You can see this on [line](https://github.com/ProgramEquity/amplify/blob/0edfc0a2ab9c35f966c62fe626e3ca4a2c381e5f/server/routes/api/checkout.js#L44).
2. Save any relevant user info to the local storage to use it later.
3. Wait for the Async response to complete, get the Stripe checkout URL  from the response object, and do a location href redirect(this will go to the Stripe checkout page with CC, ApplePay, and any other payments we have activated on Stripe).
4. If the payment goes through successfully, we redirect the user to the success page and handle the relevant user flow from there. The success URL is configured in the API file [here](https://github.com/ProgramEquity/amplify/blob/0edfc0a2ab9c35f966c62fe626e3ca4a2c381e5f/server/routes/api/checkout.js#L80).
5. If the payment goes fails, we redirect the user to will go back to the home page and we should handle the relevant user flow from there. The cancel URL is configured in the API file [here](https://github.com/ProgramEquity/amplify/blob/0edfc0a2ab9c35f966c62fe626e3ca4a2c381e5f/server/routes/api/checkout.js#L81)

Things to do:
1. On successful payment, build the complete page UI and the user handling and use the local storage or if we can use the data from Stripe's response.
2. Build the user handling flow for unsuccessful payments and handle it on the UI.


Additional notes and URLS:
