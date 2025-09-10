# Part 1: Prepare a custom user for LiveReview to use 

## Part 1.1: Create a User starting with `LiveReview` (ex: `LiveReviewBot` or `LiveReview1914`)

If you're the admin - one way to create a user is via the Admin area (see below for steps). There are other methods to do it in the [Gitlab Docs](https://docs.gitlab.com/user/profile/account/create_accounts/) as well.

### Create a user in the Admin area[](https://docs.gitlab.com/user/profile/account/create_accounts/#create-a-user-in-the-admin-area "Permalink")

<img width="750" height="440" alt="image" src="https://github.com/user-attachments/assets/f7dbf379-455f-43cc-9002-aa8fc4215d44" />


<img width="668" height="290" alt="image" src="https://github.com/user-attachments/assets/3ec472f3-8de4-4cfc-8b54-20780bdacf0c" />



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

## Part 1.2: Provide access to relevant groups/projects to the new user



### Part 1.3: Get a PAT Token

The next step is to acquire a PAT token 

# Part 2: Supply New User's PAT to LiveReview and Trigger a Review

