- **Helmet**: Middleware to enhance the security of HTTP headers by configuring Content Security Policy (CSP), preventing clickjacking, and mitigating other vulnerabilities.

- **Express-Rate-Limit**: Middleware for limiting repeated requests to public APIs, providing a defense against brute-force and DDoS attacks.

- **Input Data Validation**: All input data is validated on both client and server sides to prevent injection attacks and ensure data integrity.

- **Cross-Origin Resource Sharing (CORS)**: Controlled access is allowed only from authorized origins, reducing the attack surface by preventing unauthorized third-party domains from interacting with the API.

- **Environment Variables**: Sensitive information like API keys, passwords, and database URIs are stored in environment variables, which are not included in the source code to avoid leaks.