# Basic usage
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/251460686-15f06638-a896-40cc-8e5b-ffc216b669b3.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T101037Z&X-Amz-Expires=300&X-Amz-Signature=81e8aab9ad9514e3607a253de1fdd2fc9ad4d73332e1cdfed63a3bab87e4c210&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=654865975)

# Customer my page for contract management
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/278324692-7cc7c499-e941-4df9-8346-1363e3a25742.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T101054Z&X-Amz-Expires=300&X-Amz-Signature=a9db052811af588aaae2e90cbf3ebed44d1b189cf622fa7fb1a1427268c145f3&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=654865975)
## Used APIs
- [subscriptionDraftLineAdd](https://shopify.dev/docs/api/admin-graphql/unstable/mutations/subscriptionDraftLineAdd)
- [subscriptionDraftLineUpdate](https://shopify.dev/docs/api/admin-graphql/unstable/mutations/subscriptionDraftLineUpdate)
- [subscriptionDraftLineRemove](https://shopify.dev/docs/api/admin-graphql/unstable/mutations/subscriptionDraftLineRemove)
- [subscriptionDraftUpdate](https://shopify.dev/docs/api/admin-graphql/unstable/mutations/subscriptionDraftUpdate)

# Payment error testing with PayPal
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/262922647-5ab4449d-78fb-4aa3-bc43-6d10879817f8.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T101117Z&X-Amz-Expires=300&X-Amz-Signature=b65fd0543549405213175dfff61c83decd0ddce52c104564abba040b51512850&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=654865975)
## Steps
1. Install your app to a **LIVE** Shopify store (dev. stores cannot use PayPal).
2. Setup your **LIVE** PayPal business account (for your store payment settings) and personal (for your test buyer).
3. After you make an initial order as subscription, you can see _Automatic Payments_ generated in your buyer PayPal settings.
4. Before you create the next order with the billing attempt associated with the PayPal account above, make the automatic payment for your store **INACTIVE**.
5. Click [Make a billing attempt], but no orders are created due to the PayPal payment agreement disabled and now you see a payment error (all error codes are available [here](https://shopify.dev/docs/api/admin-graphql/unstable/enums/SubscriptionBillingAttemptErrorCode)) in [the contract query API response](https://shopify.dev/docs/api/admin-graphql/unstable/queries/subscriptionContracts).
6. **Note that the response of `subscriptionBillingAttemptCreate` mutation has no error code (due to some time lag), so you need to query the last billing attempts a few seconds later which has the error information to handle the next action** (for production, batch process is better for querying the last billing attempt and order as the app page mentions it). 


