# API Testing ( Port Swigger Labs ) Solutions

- **Source URL:** https://medium.com/@youssefawad1357/api-testing-port-swigger-labs-solutions-2f8f7b949f9f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250909102013/https://medium.com/@youssefawad1357/api-testing-port-swigger-labs-solutions-2f8f7b949f9f
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8802 (id 8802)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **API Testing ( Port Swigger Labs ) Solutions**

7 min readFeb 15, 2025

## **→ Lab 1 ( Exploiting an API endpoint using documentation )**

- If you read the Web Security Academy article about API testing, you will find these endpoints

- so if we try to access the **/api** endpoint , we will find that it gives us this page :

- so according to the lab requirements to solve the lab to **delete ‘carlos’**
- firstly you need to sign in with ( **wiener:peter** ) as the credentials then you will find the endpoints that related to the APIs
- if you try to ’ **change email** ‘ function with new email

- it will make this HTTP Request

- so we try to change the ( HTTP Method ) to **DELETE ,** then we change the **wiener** user with ‘**carlos**’ , we will get this response

## **→ Lab 2( Finding and exploiting an unused API endpoint )**

- this lab is a little tricky
- you need to visit all the endpoints and all the functions of the lab , then you will find this js file `/static/js/forgotPassword.js` we will use it for something important, now if you change the value fo the username parameter to anything, it will give you an error
- if you add another parameter with a value ( as a parameter pollution ) , it will give `Parameter is not supported`
- so try to end the statement with a **#** as a method of parameter pollution
- it will give you `Field not specified` , so it is a hint for appending the **field** parameter
- so it you add the ‘ field ’ parameter with a random value and ends it with **#** it will give you `Invalid field` , so here is a hint for brute force the value of it
- when you fuzz on this parameter with any wordlist , you will find that a word like ( username ) give you **200 status code , so here** we succeed in that
- now go back to the js file i told you about it above , you file find this endpoint

- so here try to append this parameter as a value of the field parameter

- so now try to visit the **/forgot-password?reset\_token={token you got}**

## **→ Lab 3( Finding and exploiting an unused API endpoint )**

- while visiting the price of this product

- I have found in the Burp history this request :

- then i sent that request to the repeater to play with it and tried to change the method to **POST** to test if i can deal damage to the app

- i found this response from the server , while tells me it accepts only the **PATCH** method, so i tried to change it to **PATCH**

- it gives me this response , which enforces me to use ( **appliction/json** ) as a value of the **Content-Type** Header , so i tried to make that then i got that response.

- which was make sense because i made the ‘**Content-Type: application/json**’ with **PATCH** method and in the same time i didn’t add a json body to make the server validate it , so i tried to append a random **key:value pair** in **JSON** format to test that

- it requires a **price** parameter in the request , so i appended it with a value “**0**" to abuse the expected value.

- so i succeed in changing the price of the product and when i go to check the price in the **shop page ,** it changed to “ **0** ”

- so i complete the process then purchased the product for **$0.00**

## **→ Lab 4( Exploiting a mass assignment vulnerability )**

- Firstly try to visit all the functionalities and all the endpoints of the lab
- when you add any product to the cart then you go to checkout

- this request will be found

- so I tried to change the **HTTP method** => **POST** to deal damage to the app i can

- that was what happened
- so I tried to append a body parameter with a value because it was a **POST** request in JSON format

- so here I remembered the first response body content

- I have copied this content to the request by changing the value of the **percentage to 100** to make the discount to 100 and then I can buy the product for free.

- so I returned to the lab and found that ( We did itttttttttttttt .)

## **→ Lab 5 ( Exploiting server-side parameter pollution in a REST URL )**

- focus here because it is the hardest lab :)

firstly when you visit the **forgot password** function

- you will find this request :

- after some playing with it , we try to add # after the user :

- **# :** means the fragment to truncate the URL
- so it gives us **‘ invalid Route ‘**
- This suggests that the server may have placed the input in the path of a server-side request
- that the fragment has truncated some trailing data.
- try to change the value from administrator%23 to ./administrator ( **to test the path traversal according to the lab description** )
- it will give us the original response
- change it to ../administrator => invalid route
- try to add more **dot dot slashes** until you find a different response from the server
- **../../../../administrator** => this returns a Not found response
- \- so according to the lab description it tells us about the **api documentation location**
- so we will try the openapi.json endpoint with its payload to be like that ../../../../openapi.json don’t forget to add the %23 ‘#’ to make the server side execute our payload

⇒ it will gives you like that :

- so if we try to apply what the response info that he tell us, we will reach to **../../v1/users/administrator/field/{}**
- we use **v1** as a manipulating with configuration of the API
- the **{}** will be the field that we have found in the js file of the forgot-password **(passwordResetToken)**
- with **#** sign at the end (don’t forget)

- These labs are very powerful and real-world scenarios BUT it is not enough for you as a bug hunter for practising on APIs Hacking
- so i will make another writeup about crAPI in which is a vulnerable app with API bugs to practise on it

→ for more writeups bro .

LinkedIn: [www.linkedin.com/in/youssef-awad-60aba4248](http://www.linkedin.com/in/youssef-awad-60aba4248)

Twitter : @pharaoh443
