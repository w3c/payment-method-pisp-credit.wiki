<p>
        <a href=
        "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/payment-method-pisp-credit/gh-pages/sct013.pml">
        <img alt="Push credit transfer flow, SEPA example" width="100%" src=
        "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/payment-method-pisp-credit/gh-pages/sct016.pml"></a>
      </p>

those flows require minimum information from the buyer (Alice). Only the first 15th characters of its IBAN. Thos characters represent the bank identifier in a normalised way.
We could consider that any bank account owner could easily find his IBAN in the SEPA area, which is the area of the PISP regulation.

Those flows are mainly based on flows required by STET API (French community). We could imagine to enhance those flows with less redirection of Browser of the buyer at the end of the processus.