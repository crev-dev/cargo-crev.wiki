While at the moment of writing, `cargo-crev` is still under active development,
it was being developed from the begging with a goal of supporting businesses
and larger organizations.

This document describes the general recommended approach.

## Root identity

On a trusted computer, a security officer would create a crev identity used
as a root identity. The purpose of this ID would be to serve as root of trust
for the whole organization. Care must be taken to properly store and secure
this identity.

Root identity is only used to sign *trust proofs*: adding (and removing)
other identities used inside the organization. These identities would be controlled
by employees directly, or in case very large organization, a hierarchy of identities
can be established.

Individual contributors within the organization would self generate their identities,
and submit them for adding to the WoT.

## Proof management

A shared git repository can be used for all identities within the organization,
or each individual can use their own git repository to publish their reviews.

Depending on the company policy proofs created by individual contributors could
be internal, or publicly available. Sharing code reviews with wider community
would be a proof of serious approach to security, and a form of giving back
to the community.

## CI pipeline

```
cargo crev verify deps  --for-id <rootID>
```

can be used in the CI pipeline (and other places) to perform trust
verification from the perspective of the root identity. Other configuration
options would define the exact details required for passing the verification,
like number of reviews required, their thoroughness, understanding etc.


## Help us help you

We're hopping that bigger entities could become a backbone of the ecosystems. 
We're very interested in improving `crev` project to be more suitable for organizations.
Please create a github issue, or contact us on gitter channel to discuss your needs. 
