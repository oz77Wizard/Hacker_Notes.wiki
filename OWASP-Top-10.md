### 1. SQL Injection
--------------------------------------------------------------------------------------------------------------------------------------------------------

Consists of insertion or injetion of either partial or complete SQL queries via the data input or text boxes of the app, or it can be also trasmitted from the CLIENT (browser) to the web application. 

    * The attack is successful if --> The injection attack can read sensitive data or modify data within the DB. 
    * Execute admin operations. 

#### Prevention:
    * Use of WAF
    * Strong Input Validation

There are 3 common types:

Inband --> Data extracted using the same channel used to inject code

Out of band --> data is retrieved using a different channel

Inferential or Blid --> no data transfer occurs


* The injection is made thru: POST Data, HTTP Headers, Cookies, Form Fields, URL Paramerters. 

### 2. File Upload Vulnerabilities

It occurs when a web server allows users to upload files to its file system without validating name, type, size, etc. 

The worst escenario is when a website allows you to upload server-side scripts (pythin, php) and is also configured to use them as code. 

* If the filename is not validaded: The attacker could overwrite critical files,
* If the size is not validaded: The attacker could cause a DoS attack, filling up the disk space. 
* If the type is not validaded: The attacker can upload code and then gain access to the server. 



