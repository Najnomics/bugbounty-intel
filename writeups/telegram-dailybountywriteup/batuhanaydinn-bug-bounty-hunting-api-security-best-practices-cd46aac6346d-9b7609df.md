# Bug Bounty Hunting — API Security Best Practices

- **Source URL:** https://medium.com/@batuhanaydinn/bug-bounty-hunting-api-security-best-practices-cd46aac6346d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143726/https://medium.com/@batuhanaydinn/bug-bounty-hunting-api-security-best-practices-cd46aac6346d
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3182 (id 3182)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — **API Security Best Practices**

Hello guys, I’m Muhammed Batuhan Aydın. I hope you are having a good week and your loved ones are with you. (Well, you don’t get lynched on Twitter) Today I decided to prepare an article that will give you a lot of information about API Security, which is one of the subjects I enjoy working with the most. This article is not only for Bug Bounters but also developers can learn a lot about what to do by reading it. So let’s get started.

I have stated that I am an OWASP Chapter Leader in my previous articles, and seriously, the best source I know about this subject belongs to OWASP. Today we will do our checklist by going through the OWASP API Security Project. Maybe you haven’t read it, but it was updated again in 2023. After reading the article, be sure to visit OWASP from this link.

## **API1:2023 — Broken Object Level Authorization**

As a developer, I am aware that this vulnerability is also very funny, but you should stop laughing and focus on the article, as it is one of the most common security vulnerabilities when doing bug bounty.

This vulnerability occurs when the API does not properly implement object-level authorization checks. This vulnerability allows a user to gain unauthorized access to or modify another user’s data.

### Let’s give an example scenario and explain it on a code.

Let’s take the API of a social media app. This API provides users with the ability to update their profile information. The API checks the user’s authentication and only allows profile updates to users logged in with the correct credentials.

However, suppose there is a broken object-level authorization vulnerability in the API. In this case, a user can use the API to update another user’s profile.

```
from flask import Flask, request, jsonify
app = Flask(__name__)
users = {
    "user1": {
        "username": "user1",
        "name": "John Doe",
        "email": "john@example.com"
    },
    "user2": {
        "username": "user2",
        "name": "Jane Smith",
        "email": "jane@example.com"
    }
}
@app.route("/profile/<username>", methods=["PUT"])
def update_profile(username):
    
    if request.headers.get("Authorization") != "valid_token":
        return jsonify({"error": "Unauthorized access!"}), 401
    
    if username in users:
        user = users[username]
        user["name"] = request.json.get("name", user["name"])
        user["email"] = request.json.get("email", user["email"])
        return jsonify({"message": "Profile updated!"}), 200
    else:
        return jsonify({"error": "User not found!"}), 404
if __name__ == "__main__":
    app.run()
```
In this example, the update\_profile endpoint uses an “Authorization” header to check the user’s authentication. However, since this check is not done correctly, any user can use this endpoint to update another user’s profile.


## **API2:2023 — Broken Authentication**

It occurs as a result of weak or incorrect implementation of the API’s authentication mechanism. This vulnerability allows unauthorized users to gain access to the system or perform unauthorized actions.

### Let’s give an example scenario and explain it on a code.

Let’s take the API of an e-commerce application. This API provides users with the ability to create an account, log in, and perform operations such as placing an order. The API checks the authentication of users and only allows users who are logged in with the correct credentials to take action.

However, suppose there is a broken authentication vulnerability in the API. In this case, the API allows transactions without properly authenticating the user.

```
from flask import Flask, request, jsonify
app = Flask(__name__)
users = {
    "user1": {
        "username": "user1",
        "password": "password1",
        "name": "John Doe"
    },
    "user2": {
        "username": "user2",
        "password": "password2",
        "name": "Jane Smith"
    }
}
@app.route("/login", methods=["POST"])
def login():
    username = request.json.get("username")
    password = request.json.get("password")
    if username in users and users[username]["password"] == password:
        return jsonify({"message": "Login successful!"}), 200
    else:
        return jsonify({"error": "Invalid credentials!"}), 401
@app.route("/order", methods=["POST"])
def place_order():
    
    if request.headers.get("Authorization") != "valid_token":
        return jsonify({"error": "Unauthorized access!"}), 401
    
    return jsonify({"message": "Order received successfully!"}), 200
if __name__ == "__main__":
    app.run()
```
It may be difficult for some of you to see the vulnerability at first glance thrown into the code.

The login endpoint is used to check the user’s authentication. However, since this check is not done correctly, any user can log in without the correct credentials.

It also uses the place\_order endpoint to control the authorization header. However, since this check is not done correctly, unauthorized users can also place an order.


## **API3:2023 — Broken Object Property Level Authorization**

Occurs when the API does not properly enforce authorization checks on object properties. This vulnerability allows one user to gain unauthorized access to or change certain features of another user.

### Let’s give an example scenario and explain it on a code.

Let’s consider the API of a project management application. This API provides users with the ability to create projects, update projects, and manage tasks in projects. The API implements object property level authorization controls to ensure that users only have certain privileges on projects.

However, suppose there is a broken object property level authorization vulnerability in the API. In this case, the API allows users to gain unauthorized access to or modify features of certain projects.

```
from flask import Flask, request, jsonify
app = Flask(__name__)
projects = {
    "project1": {
        "id": "project1",
        "name": "Project 1",
        "description": "This is project 1",
        "owner": "user1"
    },
    "project2": {
        "id": "project2",
        "name": "Project 2",
        "description": "This is project 2",
        "owner": "user2"
    }
}
@app.route("/project/<project_id>", methods=["PUT"])
def update_project(project_id):
    if request.headers.get("Authorization") != "valid_token":
        return jsonify({"error": "Unauthorized access!"}), 401
    # Yetkilendirme kontrolü
    if project_id in projects and projects[project_id]["owner"] != request.headers.get("User"):
        return jsonify({"error": "Unauthorized access!"}), 403
    # Proje güncelleme işlemi
    project = projects[project_id]
    project["name"] = request.json.get("name", project["name"])
    project["description"] = request.json.get("description", project["description"])
    return jsonify({"message": "Project updated!"}), 200
if __name__ == "__main__":
    app.run()
```
In this example, the update\_project endpoint is used to check the user’s authentication and authorization checks. However, since these checks are not done correctly, a user can use this endpoint to update another user’s projects.

Also, the authorization check is used to prevent a user who is not the owner of the project from updating the project. However, because this check is not done correctly, another user can update another user’s projects.


## **API4:2023 — Unrestricted Resource Consumption**

It occurs as a result of the API consuming resources without limitation or control. This vulnerability allows an attacker to overload the API, causing service disruption or resource exhaustion.

### Let’s give an example scenario and explain it on a code.

Let’s consider the API of a file sharing application. This API provides users with the ability to upload and download files. The API does not limit or control resources such as file size or bandwidth.

However, let’s assume there is an unlimited resource consumption vulnerability in the API. In this case, an attacker could consume the API’s resources and cause a service interruption by repeatedly uploading large files or downloading large amounts of files.

```
from flask import Flask, request, jsonify
app = Flask(__name__)
files = []
@app.route("/upload", methods=["POST"])
def upload_file():
    file = request.files.get("file")
    if file.content_length > 10 * 1024 * 1024:
        return jsonify({"error": "File size exceeds limitation!"}), 413
    files.append(file)
    return jsonify({"message": "File uploaded successfully!"}), 200
@app.route("/download/<file_id>", methods=["GET"])
def download_file(file_id):
    if file_id >= len(files):
        return jsonify({"error": "File not found!"}), 404
    file = files[file_id]
    return jsonify({"message": "The file has been downloaded!"}), 200
if __name__ == "__main__":
    app.run()
```
The upload\_file endpoint is used to control the file size. However, because this check is not performed correctly, an attacker could consume the resources of the API by repeatedly uploading large files that exceed the limit.

Also, the download\_file endpoint does not check for the existence of the file. In this case, an attacker could unnecessarily consume the resources of the API by trying to download a file that does not exist.


## **API5:2023 — Broken Function Level Authorization**

A vulnerability that occurs when an application poorly or incorrectly enforces authorization checks. This vulnerability is caused by incorrect authorization checks in functions used to control access authorization to different functions of the application.

### Let’s give an example scenario and explain it on a code.

Let’s consider a social media application. In this app, users can message, like and comment on posts. In addition, administrative users can also manage their user accounts.

```
def delete_post(post_id):
    post = get_post(post_id)
    delete(post)
    print("Post deleted successfully")
def delete_user(user_id):
    user = get_user(user_id)
    delete(user)
    print("User account deleted successfully")
delete_post(123)
delete_user(456)
```
In this example, the delete\_post function and the delete\_user function do not correctly apply authorization checks. Therefore, an attacker can call these functions directly and delete posts and user accounts without authorization.

To prevent such a vulnerability, each function must check the user role and apply the required authorizations correctly. For example, the delete\_post function should check the role of the user and only the owner or administrator of the post should allow users to delete the post. Similarly, the delete\_user function should check the role of the user and only allow admin users to delete the user account.


## **API6:2023 — Unrestricted Access to Sensitive Business Flows**

A vulnerability that occurs when an application allows unauthorized access to sensitive business processes. This vulnerability occurs when the application incompletely or incorrectly enforces the authorization and validation controls necessary to protect sensitive business processes.

### Let’s give an example scenario and explain it on a code.

Let’s consider a bank application. In this application, users can view their account balances, transfer funds and apply for loans. In addition, bank staff can manage user accounts and approve loan applications.

```
def view_balance(user_id):
    user = get_user(user_id)
    balance = get_balance(user.account_id)
    print("Account Balance:", balance)
def approve_loan(loan_id):
    loan = get_loan(loan_id)
    loan.approve()
    print("Loan approved successfully")
view_balance(123)
approve_loan(456)
```
In this example, the view\_balance function and the approve\_loan function do not correctly apply the authorization and validation checks. Therefore, an attacker can call these functions directly and unauthorizedly view account balances and approve loan applications.

To prevent such a vulnerability, each function must check the user role, correctly apply the required authorizations, and perform the necessary validation steps. For example, the view\_balance function should check the role of the user and only allow the owner of the relevant account or the bank staff to view the account balance. Similarly, the approve\_loan function should check the role of the user and only allow the bank staff to approve loan applications.


## API7:2023 — Server Side Request Forgery

A vulnerability that occurs when an application allows access to external resources without checking for server-side requests. This vulnerability allows an attacker to gain unauthorized access to the application server’s internal network or external resources.

### Let’s give an example scenario and explain it on a code.

Let’s consider a web application. This app provides a feature for users to visit a specific URL. Users can use the app to enter a specific URL and view the results.

However, the application developer provides access to external resources without controlling the requests made on the server side. For example, the fetch\_url function processes the URL entered by the user directly on the server side as if it were done by the client and displays the results to the user.

In this case, an attacker could gain unauthorized access to the server’s internal network or external resources by entering an application-specific URL. For example, an attacker could access the application server’s internal network by entering a URL such as [http://internal-server/internal-resource](http://internal-server/internal-resource), or accessing a resource under the attacker’s control by entering a URL such as [http://malicious-site.com/malicious-resource](http://malicious-site.com/malicious-resource).

```
def fetch_url(url):
    response = http.get(url)
    print("Response:", response)
fetch_url("http://example.com")
```
In this example, the fetch\_url function provides access to the URL entered by the user without checking the requests made on the server side. Therefore, an attacker can use this function to gain unauthorized access to the server’s internal network or external resources.

To prevent such a vulnerability, it is necessary to control the requests made on the server side and to access only secure and reliable resources. For example, the fetch\_url function should validate the URL entered by the user and only allow a certain range of domains or IP addresses.


## API8:2023 — Security Misconfiguration

A security vulnerability that occurs when an application’s security settings are configured incorrectly or incompletely. This vulnerability allows attackers to exploit the application.

### Let’s give an example scenario and explain it on a code.

Let’s consider a web application. This application provides users with a blogging platform. Users can create, edit and publish blog posts.

However, the application developer has configured the security settings incorrectly or incompletely. For example, measures such as application server, firewall, or access controls may be missing. Also, default passwords or weak authentication methods can be used.

In this case, an attacker could gain unauthorized access or gain access to sensitive data by exploiting the application’s vulnerabilities. For example, an attacker could gain unauthorized access to the database or other system components by directly accessing the application server. Also, an attacker can hijack user accounts using weak authentication methods.

```
def login(username, password):
    if username == "admin" and password == "admin123":
        print("Login successful")
    else:
        print("Login failed")
def create_blog_post(title, content):
    print("Blog post created:", title)
login("admin", "admin123")
create_blog_post("New Blog Post", "This is the content of the blog post")
```
The login function validates the username and password using a secure authentication method. The is\_valid\_credentials function uses a secure method to check the correctness of the username and password. The is\_authenticated function checks if the user is logged in. This way, security settings are configured correctly and security misconfigurations are avoided.


## API9:2023 — Improper Inventory Management

A security vulnerability that occurs when an application performs inventory management operations incorrectly or incompletely. This vulnerability allows attackers to manipulate items in inventory or gain access to incorrect information about items in inventory.

### Let’s give an example scenario and explain it on a code.

Let’s consider an e-commerce application. This application offers users the opportunity to purchase various products. Users can add products to the cart, purchase and track their orders.

However, the application developer performed the inventory management operations incorrectly or incompletely. For example, it does not correctly update the stock amount of products in the inventory. In addition, security controls or verification mechanisms for products in inventory may be missing.

In this case, an attacker could exploit inventory management vulnerabilities to manipulate items in inventory or access incorrect information about items in inventory. For example, an attacker might mislead users by understating the stock of an item in inventory, or make it look like it’s out of stock.

```
inventory = {
    "product1": {
        "name": "Product 1",
        "price": 10,
        "stock": 5
    },
    "product2": {
        "name": "Product 2",
        "price": 20,
        "stock": 10
    }
}
def add_to_cart(product_id):
    if product_id in inventory and inventory[product_id]["stock"] > 0:
        print("Product added to cart:", inventory[product_id]["name"])
        inventory[product_id]["stock"] -= 1
    else:
        print("Product not available")
def get_product_stock(product_id):
    if product_id in inventory:
        print("Product stock:", inventory[product_id]["stock"])
    else:
        print("Product not found")
add_to_cart("product1")
add_to_cart("product1")
add_to_cart("product1")
add_to_cart("product1")
add_to_cart("product1")
add_to_cart("product1") 
add_to_cart("product1") 
add_to_cart("product2")
get_product_stock("product1")
get_product_stock("product2")
get_product_stock("product3") 
```
The add\_to\_cart function allows the user to add products to the cart. However, it does not accurately update the stock quantity of the products in the inventory. Therefore, an attacker can use the add\_to\_cart function to add items in the inventory to the cart without checking the stock amount.

Also, the get\_product\_stock function allows the user to get the stock quantity of a product. However, due to missing security checks or verification mechanisms for items in the inventory, an attacker can access incorrect information about items in the inventory using the get\_product\_stock function.


## **API10:2023 — Unsafe Consumption of APIs**

It is a scenario that addresses the issue of insecure consumption of APIs. In this scenario, it occurs as a result of a user insecurely consuming an API.

### Let’s give an example scenario and explain it on a code.

Alice, a mobile application developer, wants to develop an application that allows users to get up-to-date news using a news API. She decides to use a popular news API for this.

However, instead of consuming the API securely, Alice decides to store the API key and other credentials directly on the client side (for example, via mobile app code). This increases the risk of the API key and credentials being compromised by malicious users.

```
import requests
api_key = "API_KEY"
def get_news_data():
    api_url = "https://api.news.com/news"
    
    headers = {
        "Authorization": api_key
    }
    
    response = requests.get(api_url, headers=headers)
    data = response.json()
    
    print(data)
get_news_data()
```
We create a header using the API key in the headers variable and add this header to the request. This is passing authorization information to the API. However, when we run this code directly on the client side, we expose the API key for all to see.

In this case, if an attacker gets hold of this API key, they can gain unauthorized access and misuse the API. For example, it can change news, delete or take other harmful actions.


We will convey the continuation and our new experiments in our next articles. Follow me ask your questions and don’t forget to enjoy life

🌈 Are you ready to embrace the magic of hacking? Then join me, and let’s set forth on this incredible journey together! Follow me on Twitter [@Telumak](https://twitter.com/Telumak) and connect with me on LinkedIn [Batuhan Aydın](https://www.linkedin.com/in/batuhan-aydinn/) to stay updated with the latest adventures.

May the hack be with you! 🌟💻✨
