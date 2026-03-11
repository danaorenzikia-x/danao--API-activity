1. Authentication vs Authorization:
o What is the difference between Authentication and Authorization in our
code?
o Answer:
Authentication verifies who the user is by checking their login credentials such as email and password. Authorization determines what the authenticated user is allowed to do, such as accessing certain routes or performing specific actions based on their role.
2. Security (bcrypt):
o Why did we use bcryptjs instead of saving passwords as plain text in
MongoDB?
o Answer:
We use bcryptjs to hash passwords before storing them in MongoDB, which protects user data if the database is compromised. Hashing makes the password unreadable, unlike plain text which can easily be stolen.
3. JWT Structure:
o What does the protect middleware do when it receives a JWT from the
client?
o Answer:
When the protect middleware receives a JWT from the client, it verifies the token using JSON Web Token. If the token is valid, it decodes the user information and allows access to the protected route; if not, the request is rejected.