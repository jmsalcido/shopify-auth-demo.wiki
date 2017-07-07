These are the credentials for the `ns-integration-1` test application that I created on Shopify just for testing, we will obtain the real OAuth token from Venzee, we will not generate it.

```shell
export SHOPIFY_API_KEY="cc576fe85526f9bdc80ec1097f67a2ce"
export SHOPIFY_SECRET="790cc9508e23040fb4deca7096e99b3b"
export SHOPIFY_REDIRECT_URI="http://localhost:8080/callback"
```

Update the `index.js` file from that project to look like this:

```javascript
const auth = new Auth({
    'apiKey': process.env.SHOPIFY_API_KEY,
    'sharedSecret': process.env.SHOPIFY_SECRET,
    'redirectUri': process.env.SHOPIFY_REDIRECT_URI,
    'scopes':  ['read_products', 'read_orders', 'read_customers', 'write_products'] 
});
```

As we are writing products, we need the scope of `write_products`

In order to use Shopify OAuth tokens, we need to pass the header:

`X-Shopify-Access-Token`

This issue will be open until we close User Story 2.


## How to use project
- `git clone https://github.com/jmsalcido/shopify-auth-demo.git`
- `npm run configure`
- `$EDITOR .env`
- Add credentials above here
- `source .env`
- `npm install`
- add `write_products` scope in index.js
- `npm start`
- visit URL in shell.
