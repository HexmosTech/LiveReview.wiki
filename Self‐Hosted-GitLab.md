# Part 1: Prepare a custom user for LiveReview to use 

## Part 1.1: Create a User starting with `LiveReview` (ex: `LiveReviewBot` or `LiveReview1914`)

If you're the admin - one way to create a user is via the Admin area (see below for steps). There are other methods to do it in the [Gitlab Docs](https://docs.gitlab.com/user/profile/account/create_accounts/) as well.

### Create a user in the Admin area[](https://docs.gitlab.com/user/profile/account/create_accounts/#create-a-user-in-the-admin-area "Permalink")


Prerequisites:

-   You must be an administrator for the instance.

To create a user:

1.  On the left sidebar, at the bottom, select **Admin**.
2.  Select **Overview > Users**.
3.  Select **New user**.
4.  In the **Account** section, enter the required account information.
5.  Optional. In the **Access** section, configure any project limits or user type settings.
6.  Select **Create user**.

GitLab sends an email to the user with a sign-in link, and the user must create a password when they first sign in. You can also directly [set a password](https://docs.gitlab.com/security/reset_user_password/#use-the-ui) for the user.

<img width="750" height="440" alt="image" src="https://github.com/user-attachments/assets/f7dbf379-455f-43cc-9002-aa8fc4215d44" />


<img width="668" height="290" alt="image" src="https://github.com/user-attachments/assets/3ec472f3-8de4-4cfc-8b54-20780bdacf0c" />

If you created a regular user - you may see that they don't have any group/project access:

<img width="750" height="450" alt="image" src="https://github.com/user-attachments/assets/c82c935f-66c2-4196-bbb5-595c2f77b917" />



## Part 1.2: Provide access to relevant groups/projects to the new user

You can manually goto the appropriate projects/groups and add the new user as a member:

<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/76236f69-d663-4def-b2a1-57a45505b1d5" />

And give them at least developer/maintainer permission:

<img width="540" height="502" alt="image" src="https://github.com/user-attachments/assets/1dd8b073-9abf-4cc7-9a1d-4b6c040d11d8" />

Now in admin area - you can see the access:

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/fbf035dc-3c5f-474b-9068-030f9392bf27" />

### Part 1.3: Get a PAT Token

The next step is to acquire a PAT token for the new user (so that LiveReview can act on this new user's behalf)

One option - if you're an admin is to *impersonate* as the new user:

<img width="700" height="170" alt="image" src="https://github.com/user-attachments/assets/9b96d6f3-0c21-4410-99d4-6970581d8f84" />

If you can't do that - just login as the new user with email/password.

Then Goto: `User profile icon -> Preferences -> Access Tokens -> Add New Token`

<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/96e64cea-6db8-46c5-9bc2-9599e6ca1249" />

Then give it the following permissions and create a new PAT token:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/996f24f4-434b-4a62-b7cc-4d2aef676158" />

Copy the PAT token to memory.


# Part 2: Supply New User's PAT to LiveReview and Trigger a Review

Now you can login to LiveReview and goto `Git Providers -> Self-Hosted Gitlab`

<img width="850" height="360" alt="image" src="https://github.com/user-attachments/assets/9ceb5925-cb74-4832-9bd5-8ee8979decb5" />

Fill in the details. Give any friendly name, fill in the PAT, and provide the instance URL and submit

<img width="981" height="759" alt="image" src="https://github.com/user-attachments/assets/674feb5d-c1df-40f0-81b6-817a88af4d15" />


It should fetch the user's profile (avatar) and some basic details - like this:

<img width="871" height="648" alt="image" src="https://github.com/user-attachments/assets/4875aea2-566c-4901-a8b8-6f0b3f343beb" />

Just hit `Confirm and Save` to get the connector listing:

<img width="850" height="300" alt="image" src="https://github.com/user-attachments/assets/79c282b6-a4ad-4d94-a8fa-161377c33479" />
