# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A `server` is a computer or program that listens for requests and sends back responses. It basically “serves” data to clients like your browser. The `HTTP request-response` cycle is how the client and server communicate. A request includes a method `(like GET or POST)`, an endpoint (the URL), headers (extra info like content type), and sometimes a body (data being sent). The response includes a status code `(like 200 for success)`, headers, and a body (the data returned).

An analogy that can be used to explain this is ordering from a restaurant. You're the client; you place an order (request), the waiter takes it to the kitchen (server), and then brings back your food (response). The order details are the method and the body, and the final dish is the response.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

**Middleware** in Express is a function that runs in between the request and the response. It can look at the request, change it, or stop it before it reaches the controller. **A controller** is the final function that actually sends the response back to the client, while middleware helps process things along the way.

The `next()` function tells Express to move on to the next middleware or controller. Without calling `next()`, the request will get stuck. **Middleware** is useful for things like checking if a user is logged in, logging requests, or validating data before it reaches the main logic.
Example: You can use middleware to check if a user has permission before allowing them to update data.

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

It's dangerous to put `API keys` in frontend code because anyone can see them in the browser. If someone gets your `API key`, they can use it and possibly abuse your account or cost you money. Frontend code is public, so it’s not safe for secrets.

A backend server solves this using a **proxy pattern**. The frontend sends a request to your server, and then your server makes the API request using the hidden API key. This keeps the key safe because it never goes to the browser. Environment variables `(.env)` keep the API key safe so you don't have to hardcode it into your code.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

- **First**, I would check if the route actually exists and matches the request. If the server doesn’t have a PATCH /api/bookmarks/1 route, it will return a 404 error.

- **Second**, I would check if the URL is spelled correctly in Postman. Even a small mistake like /api/bookmark/1 "instead of" /api/bookmarks/1 can cause a 404.

- **Third**, I would check if the server is running and listening on the correct port. If the server isn’t running or you’re hitting the wrong port, the request won’t reach the correct route.

- I might also check if there’s a typo in the route method (like using app.put instead of app.patch) or if middleware is blocking the request before it reaches the route.
