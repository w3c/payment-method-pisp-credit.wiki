Welcome to the payment-method-pisp-credit wiki!

== Business flow as described by the STET API documentation ( French banking community == 

4.5.2.	Business flow
The PSU buys some goods or services on an e-commerce website held by a merchant. Among other payment method, the merchant suggests the use of a PISP service. As there is obviously a contract between the merchant and the PISP, there is no need of such a contract between the PSU and this PISP to initiate the process.
Case of the PSU that chooses to use the PISP service:
-	The merchant forwards the requested payment characteristics to the PISP and redirects the PSU to the PISP portal.
-	The PISP requests from the PSU which ASPSP will be used.
-	The PISP prepares the payment request and sends this request to the ASPSP. 
-	The ASPSP saves the payment request and answers to the TPP through a location link of the saved payment request. The ASPSP also provides the URL to be used for redirecting the PSU.
Afterwards
-	The TPP redirects the PSU to the ASPSP which authenticates the PSU
-	The ASPSP asks the PSU to give (or deny) its consent to the payment request
-	The PSU chooses which of its accounts shall be used by the ASPSP for the future Credit Transfer.
-	The ASPSP redirects the PSU to the PISP through the call-back URLs provided by the latter.



<a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/payment-method-pisp-credit/gh-pages/sct012.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/payment-method-pisp-credit/gh-pages/sct012.pml"/></a>
