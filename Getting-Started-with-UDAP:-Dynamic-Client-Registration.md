Trusted Dynamic registration is a natural place to begin and it's the starting point for our HL7 FHIR connectathon track scenarios and testing with the UDAP Test Tool.

This registration workflow isn't an anonymous one like the OAuth Dynamic Client Registration standard on its own might be; UDAP extends that protocol to add a trust validation step so DCR instead becomes a grammar for registering a client application that has already been vetted (out of scope for now) using its digital certificate for dynamic discovery of verified client app attributes. This helps scale the number of client applications used on an ecosystem.

So, as a first step in prototyping Trusted Dynamic Client Registration you'll want to begin with a FHIR client application that can make POST and GET requests and has the necessary elements already stood up because a server engaging in a trusted workflow is going to check for https: and that the pages the client claims are live. Some servers will also want to send a confirmation email to the asserted developer email address before activating the client_id, so all the elements provided during registration need to be part of a functioning FHIR client application that is live on the public internet.

The UDAP Test Tool is also expecting traffic to originate from the declared IP address, so if your requests are coming from a variety of IP addresses, the test tool may not be a workable starting point for your development and troubleshooting. You can get more incremental feedback from a test server instead.

Generate software statement according to step 2 of [UDAP Dynamic Client Registration](https://www.udap.org/udap-dynamic-client-registration.html).  

Find a tool to sign JWTs. Some libraries are listed on [https://jwt.io/](https://jwt.io/), as a starting point.
*please add examples here*

Sign the software statement and POST it to the registration endpoint that you discovered in the endpoint metadata.

