**STATUS**: We have moved work on this specification to [payment-method-credit-transfer](https://github.com/w3c/payment-method-credit-transfer/issues).

In this wiki, we try to explore different flows with the same context : a PISP could provide trust between the merchant and the bank of the buyer.

3 workflows are proposed:
* [Initiation First](https://github.com/w3c/payment-method-pisp-credit/wiki/Flows-%22Initiation-first%22) in where the PISP is doing the initiation of the credit transfer at the bank before the authentication of the buyer (payer) 
* [Authentication First](https://github.com/w3c/payment-method-pisp-credit/wiki/Flow-%22authentication-first%22): the payer is doing the authentication at his bank then the PISP could initiate the credit transfer using a token provided during the authentication
* [PISP provides App](https://github.com/w3c/payment-method-pisp-credit/wiki/Flow-%22PISP-provides-its-App%22): the payment App is provided by the PISP in order to get a smarter link between merchant, buyer, bank trough the PISP 

all those flows are subject to comments and modifications.

Read the draft [PISP Credit Transfer Payment](https://w3c.github.io/payment-method-pisp-credit/).