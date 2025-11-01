# Security Issues 

# 

# Securing, and encrypting our user’s sensitive information is a key goal in our design philosophy. Unwanted access to this information can jeopardize business security and reveal sensitive information about businesses.

Information the app will store includes customer information, such as names and emails, login credentials, and intricate business analytics. Other protections at the development level can include hiding sensitive information by using environment variables and not hardcoding. 

We must also be sure the .env file is in .gitignore when committing code to github for security reasons, and that user input must also be sanitized to prevent SQL injection and cross-site scripting. In addition to sanitizing input, we could look to store hashed passwords and not plain text for extra security encryption. As well as use HTTPS to encrypt communication between the client and server.

Rate limiting is a common security measure to limit log in attempts to prevent brute force attacks on the app. This will also be important to use sessions or JSON Web Tokens (JWTs) to keep track of logged-in users

# 

# Attack Vectors & Prevention 

Considerations for the app that must taken into account for the security of the user’s data and the app in general. 

Attack vectors that an advisory might try to use include:  

* The login page to access an account that might not belong to them   
* The application itself through the use of AI agent, unprompted request to break the system   
* AI agent will provide inaccurate information to the user 

The biggest concern that is identified is prompt injection. This concern is both to a user who inadvertently breaks the system or a hacker who does it for malicious purposes. This can include making a request that ignores previous rules set for the AI and will execute regardless.   
This is unique to LLM because we prompts are not generated the same. Output is probabilistic and getting the same exact response does not happen. A user can input anything. 

This is similar to another security risk to account for is improper output handling. Without validating or sanitizing outputs then this will become a user can retrieve information through the LLM. 

Another possibility is misinformation. LLM are not perfect and could give wrong/ill-advised answers and present it as fact. This spells problematic for the user as they wouldn’t know better without verifying the information themselves, however it spells even more legal trouble. 

Security Framework in Use :  
 [https://genai.owasp.org/llmrisk/llm01-prompt-injection/](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)  
[https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)  
[https://www.stackhawk.com/blog/top-llm-security-risks/](https://www.stackhawk.com/blog/top-llm-security-risks/)

Using the OWasp LLM top ten along with the guidelines to resolve the issues as follows:   
	  
Login Page:

* Encryption through OpenSSL   
* OAuth for authentication or GoogleAuth   
* Input validation DOMPurify for React validator.js   
* Strong password policy 

	AI agent Prompt injection 

* Require human approval for high risk actions \- credential proof   
* Implementation of input and output filters, immutable instructions   
* Utilization of OpenAI moderation API 

	  
	Improper Output Handling 

* Apply the concept of zero trust by applying input validation  
* Restrict model to certain callable functions that it can access and execute

Since GURU bot focus is on providing insights to a business owner then having accurate information is important.  Remedy for information retrieval is to implement the use of a RAG system (Retrieval-Augmented Generation).  
