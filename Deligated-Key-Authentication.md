Deligated Auth Key method

# Overview

Deligated Key Authentication provides Web2 developers with a login and authentication method that is based on Ethereum and is password-less. It will use the same set of APIs that Web2 developers are already familiar with. This method is superior to logging in through signing a message with an Ethereum key because of the following reasons.

**1. Privacy**: Users can *either* a) login **anonymously** *or* b) bind the login session with an Ethereum Address / ENS name. If the user logins in anonymously, the website does not learn the user's Ethereum address. And during the session, if the user chooses to identify themselves with Eth Address or ENS name, they can do so without changing the session or authentication token.

**2. Security**: The user's Ethereum key is not directly used. Instead, a deligated key is generated for each website and not shared between websites. This prevents man-in-the-middle attack, where a website forwards the login challenge from one site to another. If a device's login key is compromised, its Ethereum key is not leaked.

**3. User Experience**: The user, having logged in, can decide how long the session remains active (e.g. at home, longer sessions are allowed). The user doesn't need to do anything on the UI level, even if the website session times out and requires re-authentication; the authentication happens silently. This prevents modern-day awkwardness such as "session expired, please log in and restart whatever you are doing".

**4. Decentralization**: No other servers are involved when a webserver allows users to log in using ETH Address. However if ENS is used, a node is involved.

# Basic Mechanism

When a user logs in on a website:
The user's wallet derives a deligated auth key 𝑎 at the login by deriving from their Ethereum key 𝑒, using the website's domain name as the derivation factor.
The website generates a challenge which the user answers by signing it. At this point, the website acknowledges a user identified by the public key of 𝑎, and it doesn't know the user's Ethereum address. Therefore it doesn't know the user's net-worth represented by the Ethereum balance (Privacy concern).
If the user so chooses, the user submits an Ethereum address of 𝑒 and the public key of 𝑒, proving that they are the address owner. The website can verify the relationship between 𝑎 and 𝑒.

This provides an "adaptive" identification method. For example, a user who visits an e-commerce website to buy some products would, at first, not want to be identified but still desires convenient login based on their Ethereum key. Later, when the user starts to be interested in the community discussion, such as product review, they can submit their Ethereum address and establish that he has always been the owner of that Ethereum address.

On top of this Privacy improvement, it also provides more Security. When the user generates a deligated auth key, the Ethereum key is used. On mobile phones, the user unlocks the Ethereum key through a fingerprint scan. Under the hood, it triggers an action in the mobile security strongbox. When this is done, the auth key can stay in the browser, and further authentication would not require the user to unlock the Ethereum key.

Through such a mechanism, the role of each key is fixed. Therefore, an Ethereum key will be solely for the authorisation of transactions or messages, not for authentication against a website. This closed the door for any attack which coerces the user to sign a harmful message.

It also prevents a man-in-the-middle attack where a website asks a user to authenticate while itself act as the user on another website. This is because each website will have its own deligated key.

Since the auth key stays with the browser, the browser can determine how safe the session is. For example, a mobile phone constantly being used by a user will keep any session lasting. If any login session expires, the webserver will require re-authentication through a challenge. Knowing the user is active, the browser can silently sign that challenge with the delegated auth key without bothering the user.

# Specification

.... [nick and Weiwu working on it]