LiveReview provides support for various Git-based code hosting services. You can add a new Git providers via `Git Providers  -> Select Git Provider`

<img width="957" height="440" alt="image" src="https://github.com/user-attachments/assets/9b7a20d7-9e00-45f3-a075-c488a1f34ac5" />

Regardless of the provider - we recommend the following method of integration:

1. Create a custom user with a name starting with `LiveReviewBot`. Example `LiveReviewBot1850`.
2. Give relevant project access to this user
3. Get API key for the user
4. Supply LiveReview with the API key and user details
5. Trigger AI code review on MRs

For the steps (1), (2) and (3) above - the steps are a bit different for each platform - so we will provide the exact steps or resources to achieve them.

## But - why don't you automatically integrate the platform?

We have experimented with automatic integration and decided there are too many "gotchas" with automated integration such as:

1. Automatic User Creation APIs are highly limited - and many necessary actions depend on subtle or unclear API details of respective platforms. Automatic user management via APIs across platforms is not reliable.
1. In the MR comments - the name that appears will usually be that of a human user for auto integration - this is misleading
1. It is harder to audit and control access via automatic integration in a unifdied way across platforms
1. For automatic integration - there are many limits to the level of MR interaction possible

Overall - we **strongly recommend** - the steps we have outlined below to create git integration. This is a *one-time action*,
which once you've configured demands no or minimal effort from you to maintain. The overall productivity benefits provided by
automatic AI code review will make your effort to set this up worthwhile.

## Git Integration Guide by Platform

[Self-hosted Gitlab](gitprovider/Self-Hosted-Gitlab)