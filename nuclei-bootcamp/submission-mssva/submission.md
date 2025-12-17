## Challenge ID
CH1

## Target URL
http://127.0.0.1:8001/login

## Finding Summary
Authentication bypass due to improper input validation. The login endpoint issues an access token when only the `username` field is supplied, without requiring or validating a password. This allows unauthorized users to obtain internal access tokens.

## Detection Method
Manual HTTP request analysis using `curl` by sending a POST request with a JSON body containing only the `username` parameter and observing the authentication token in the response.

## Template File
ch1.yaml


## Challenge ID
CH2

## Target URL
http://127.0.0.1:8002/download

## Finding Summary
The application exposes a file download endpoint without authentication or authorization checks. Any file present inside the server’s base directory (`/tmp/files`) can be accessed directly by supplying its filename as a request parameter. This results in insecure direct object reference (IDOR) and sensitive file disclosure.

## Detection Method
Manual testing using `curl` by directly requesting filenames through the `file` parameter. The server responds with the file contents if the requested file exists in the base directory, indicating missing access control on file resources.

## Template File
ch2.yaml


## Challenge ID
CH3

## Target URL
http://127.0.0.1:8003/api/orders/{order_id}

## Finding Summary
The API endpoint implements improper authorization by validating only the presence of an Authorization header without verifying its authenticity or enforcing ownership checks on order resources. As a result, any arbitrary token can be used to access order details belonging to other users, leading to an Insecure Direct Object Reference (IDOR) and Broken Object Level Authorization (BOLA).

## Detection Method
Manual testing using curl by sending requests to the order endpoint with arbitrary Authorization header values and modifying the order identifier in the URL. Successful responses containing order data confirm broken access control.

## Template File
ch3.yaml


## Challenge ID
CH4

## Target URL
http://172.16.13.89:9004/

## Finding Summary
The target service exhibits security misconfiguration as critical HTTP security headers are missing in server responses. The absence of headers such as Content-Security-Policy and X-Frame-Options increases the risk of client-side attacks including clickjacking and cross-site scripting.

## Detection Method
Black-box testing was performed by analyzing HTTP response headers from the target service. A custom Nuclei template was used to detect missing security headers based on response behavior without interacting with application logic or performing intrusive actions.

## Template File
ch4-security-headers-misconfig.yaml