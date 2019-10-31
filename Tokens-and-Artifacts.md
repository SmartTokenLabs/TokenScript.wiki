This is source material that can be incorporated to TokenScript's Oasis repo once Oasis opened its door.

----

# Artifact and Tokens

This article serves to tell the difference between a token (defined with a `<token>` element) and artifacts (defined with a `<data>` element). I will start by giving examples and end with a definition.

Imagine a token with these attributes:

    {
     "objectClass": "CarToken",
     "ownerAddress": "0xdecafbad",
     "colour": "red",
     "rego": "4JHLC"
     "VIN": "KL3TA48E9EB541191"
    }

It might be associated with a few types of objects, the owner of the car, lends it to Bob for 3 days, Alice will create an authorisation, which is an artifact with properties:

    {
     "objectClass": "AuthorisationToUse",
     "car": "rego=4JHLC",
     "user": "Bob",
     "start": 2019-09-09,
     "end": 2019-09-10,
     "allow": ["drive", "refuel", "service", "park", "locate"],
     "deny": ["collateralise", "sell", "trade", "lease"],
     "issuer": 0x809384902...80957FF # this is an Operational property derived from the signature
    }

Let's move to a more advanced scenario of objects derived from the original CarToken. Let's say Alice collateralises it to get a loan, a *CollateralisedDebtObligation* token would be created:

    {
    "objectClass": "CollateralisedDebtObligation",
    "collateralType": "CarToken",
    "collateral": "VIN=KL3TA48E9EB541191",
    "value": 35,
    "CreateTimeStamp": 2019-09-09,
    "maturity": 2020-09-09
    }

The two cases (authorisation and *CollateralisedDebtObligation* token) look alike, but this time the new thing is called a token, not an artifact. There are 2 reasons.

First, authorisation is an artifact depending on the *CarToken*. It doesn't have to affect the status of the *CarToken*. For example, on Alice's mobile phone, the authorisations can be displayed below the car token in a list. Alice can authorise her entire family to use the car with several authorisations or a multi-user authorisation.

On the other hand, *CollateralisedDebtObligation*, also depending on the *CarToken*, affects the status of the *CarToken*, since a collateralised car can't be collateralised again, nor can it be sold (without changing the loan). On Alice's mobile phone, the car might be displayed with a "collateralised" tag, together with a *CollateralisedDebtObligation* token to remind her of the payment obligation and allow her to do things like withdrawing from its line of credit. One can imagine that in this case the car token is extended to include its collateralisation. Since json doesn't support namespace, I'll use a comment to denote the extended attribute:

    {
     "objectClass": "CarToken",
     "ownerAddress": "0xdecafbad",
     "colour": "red",
     "rego": "4JHLC"
     "VIN": "KL3TA48E9EB541191",
     "collateralised": TRUE # look up CollateralisedDebtObligation token contract
    }

Therefore it can be used to affect the available actions of a *CarToken*, since the condition for "trade" action might be:

    !(collateralised=TRUE)

The second difference is that AuthorisationToUse has no actions. For example, it can't be traded. When the user Bob have an authorisation, he didn't see *authorisation* token next to the car token, but just the CarToken, with its permitted actions listed. If Alice sends Bob a second authorisation, maybe because the first is expiring, Bob doesn't see two distinct *AuthorisationToken* each with a *CarToken* in it; instead, Bob sees just one Token, with expiry extended.

An authorisation would be a token, if it represents a lease. This is the case when the authorisation is obtained through a transaction, that is, Bob paid to obtain a lease of the car. The lease might even be transferrable.

But not every object derived from a CarToken can be a token. Transfer of ownership, for example, is an event. An event is an artifact too:

    {
    "owner": 0xdecafbad,
    "newOnwer": 0xbaddecaf,
    "EventBlockId": 1234546, # this is an Operational Attribute, not declared in the event's ABI
    "EventTransactionId", 0x83480327027503...03082FF # also an Operational Attribute
    }

Even if the Transfer of ownership event has a 1-to-1 relationship with another token, e.g. *StampDuty* token, and that the event's properties coincides with the attributes of that token, the event is still an artifact and the StampDuty still a token, not the same thing. The event artifact only exists in the scope of the token, while the *StampDuty* token has its own scope. (It also does not *have to* inherit the event's properties). This relationship is similar to how a SalesOffer artifact, which has price information, from the view of blockchain, has a 1-to-1 relationship with the SalesContract token, which is created by the buyer sending a transaction with SalesOffer artifact as payload, and every *SalesOffer* artifact property becomes a *SalesContract* token attribute, they are still two different thing.

Conclusion:
![Venn Diagram of Artifacts and Tokens](https://github.com/AlphaWallet/TokenScript/raw/ens/doc/img/artifacts%2Btokens.svg)
