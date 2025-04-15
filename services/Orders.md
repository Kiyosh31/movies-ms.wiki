# Orders

Once the user select one or more movies the order will take place in database with a `payment status: pending` property placed as default, this will emit a message to rabbitmq and then to `payment service` which will process the payment in `Stripe` if this is successful will emit another message to rabbitmq and change the `payment status: complete` only then the user will be able to access the movies
