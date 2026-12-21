# Breaking Boundaries

- **Source URL:** https://medium.com/@asadullahevan/breaking-boundaries-vertical-privilege-escalation-to-admin-via-insecure-direct-request-f4897877649f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905133010/https://medium.com/@asadullahevan/breaking-boundaries-vertical-privilege-escalation-to-admin-via-insecure-direct-request-f4897877649f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9754 (id 9754)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Breaking Boundaries: Vertical Privilege Escalation to Admin via Insecure Direct Request**

**I’m excited to share a recent finding during a web application penetration test. The application was fully API-based, and during my analysis, I discovered a privilege escalation vulnerability.**

While reviewing the API endpoints, I identified one that returned user information based on a user ID. Upon further inspection, I noticed a parameter called `user_type`, which was set to `4`. This parameter appeared to control the level of user access within the application.

Further investigation revealed that by modifying the `User ID` to another valid user's ID, I could access their data indicating a lack of proper access controls.

The target user had a `user_type` value of `1`, which appears to correspond to an admin role. This suggests that changing my own account’s `user_type` from `4` to `1` might be a potential way to escalate privileges and gain admin access, if proper authorization checks are not enforced server-side.

During testing, I removed the `user_id` parameter from the request and sent it to the server. In response, I received a **"405 Method Not Allowed"** status, indicating that the **GET** method is not permitted without specifying a user ID. However, the response headers revealed which HTTP methods are allowed when the `user_id` is omitted.

From the response headers, I observed that the **POST** and **PUT** methods are allowed when the `user_id` parameter is not provided. To explore this further, I constructed a **POST** request with a manually crafted JSON body containing only basic fields such as `email` and `phone_number`. When the request was sent to the server, the response returned **“415 Unsupported Media Type”**, indicating that the format of the request body was not supported by the server. This suggests that the `Content-Type` header or the structure of the request body does not meet the server’s expected format.

To address the **“Unsupported Media Type”** response, I changed the `Content-Type` header from `application/x-www-form-urlencoded` to `application/json`, as the request body was being sent in JSON format. This change aligns the content type with the actual structure of the data being submitted.

This time, server responded with a **200 OK** status; however, the response body returned a **“Bad Request”** message. This indicates that while the POST method is accepted, the issue lies in the structure or content of the request body.

While analyzing other API endpoints, I discovered something interesting in the **password change API**. Normally, when changing the account password, the request requires four parameters: `old_password`, `new_password`, `confirm_password`, and `user_id`.

When testing the password change request, I noticed that removing any of the required parameters resulted in the same error previously observed when using an incorrect `Content-Type`. This indicates that some required parameters were missing when the server responded with a **200 OK** status, but the response body returned a **"Bad Request"** message. To further investigate, I attempted to include additional parameters such as `user_type`, `first_name`, `last_name`, and others to observe the server’s behavior.

After further testing, I identified the correct set of required parameters. Upon submitting the request with all necessary fields, the response body returned a message stating **“User details saved successfully”**, indicating that the operation was successful. Since the request was made using the **POST** method, it appears the server added a new user to the database. Notably, I had set the `user_type` to `1`, which corresponds to an admin role implying that the newly created user was granted **admin privileges**.

Next, I attempted to use the **“Forgot Password”** feature by sending a reset link to the email address associated with the newly created admin account. However, due to an issue on the website’s side, the password reset link was not generated or delivered correctly.

Initially, I created the admin user by crafting a manual **POST** request, but I did not include a `password` field in the request body. As a result, the user was created successfully, but I was unable to log in due to the missing password.

I then attempted to create another admin user, this time including the `password` parameter in the request body. The server responded with **"User updated successfully"**, but I still could not access the account. This suggests that while I am able to create admin users via crafted requests, I am currently unable to log into those accounts due to issues with password setup or the password recovery mechanism on the application side.

Since creating an admin account via the **POST** method did not allow me to log in, I shifted my approach and used the **PUT** method to upgrade an existing account to which I already had access. I crafted a **PUT** request including parameters such as `user_id`, `email`, `phone_number`, `user_type`, `first_name`, and `last_name`. The only change I made was updating the `user_type` to `1`, while keeping the rest of the user information the same.

The server responded with a **200 OK** status and a message indicating the update was successful. This confirmed that I was able to escalate the privileges of an existing user to the admin level through a crafted **PUT** request.

After performing the update, I verified the user details by querying the API with the corresponding `user_id`. This time, the response showed that the `user_type` had been successfully changed from `4` to `1`, confirming the privilege escalation.
