# Integrate Stripe in Ruby on Rails
The first step is adding the Stripe gem to your application’s **Gemfile**: `gem 'stripe'`

## Configuring the application
The application makes use of your publishable and secret API keys to interact with Stripe. An initializer is a good place to set these values, which will be provided when the application is started.

Add the following to **config/initializers/stripe.rb**:
```ruby
Rails.configuration.stripe = {
  :publishable_key => ENV['PUBLISHABLE_KEY'],
  :secret_key      => ENV['SECRET_KEY']
}

Stripe.api_key = Rails.configuration.stripe[:secret_key]
```
These keys values are pulled out of environmental variables so as not to hardcode them. It’s best practice not to write API keys into your code, where they could easily wind up in source control repositories and other non-private destinations.
## Creating the controller
before Checkout, you need to identify your products.
```ruby
product = Stripe::Product.create({
            name: title,
            images: [image_link],
            description: description
          })
```
for more information [Stripe API](https://stripe.com/docs/api/authentication)
now create a Checkout Session.
```ruby
session = Stripe::Checkout::Session.create({
  payment_method_types: ['card'],
  line_items: [
    price_data: {
      product: '{{PRODUCT_ID}}',
      unit_amount: '{{amount in cents}}',
      currency: 'usd',
    },
    quantity: 1,
  ],
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
})
```
## Creating the views
You need also to add the stripe checkout javascript in
```ruby
    <%= javascript_include_tag 'https://js.stripe.com/v3/', 'data-turbolinks-track': 'reload' %>
```
Next, pass the Session ID to your client and redirect your customer to Checkout to complete payment.
```javascript
var pk = '<%= ENV["PUBLISHABLE_KEY"] %>';
var stripe = Stripe(pk);
var checkoutButton = document.getElementById('checkout-button');

checkoutButton.addEventListener('click', function() {
  stripe.redirectToCheckout({
    // Make the id field from the Checkout Session creation API response
    // available to this file, so you can provide it as argument here
    // instead of the {{CHECKOUT_SESSION_ID}} placeholder.
    sessionId: '{{CHECKOUT_SESSION_ID}}'
  }).then(function (result) {
    // If `redirectToCheckout` fails due to a browser or network
    // error, display the localized error message to your customer
    // using `result.error.message`.
  });
});
```
## Integrating Stripe
Adding the Stripe credentials
Firstly, you have to sign up on Stripe.
Then, you can find the development and production keys for Stripe on your dashboard, under developers => API keys. The keys that you will see now are for production. To see development keys click to 'view testing data'.

## Testing
For testing purposes, you can use the card 4242 4242 4242 4242 with random CVC code and date. you can check [Stripe test](https://stripe.com/docs/testing).  After submitting we should be redirected to our success page.
And if we go on Stripe in payments, we should see an email and amount, status, customer, and date.