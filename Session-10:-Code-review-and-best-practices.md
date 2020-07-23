Code review is, hopefully, part of each development process for any organization. 
Integrating some security elements in code review can prevent a lot of vulnerabilities.
In this session we will review code, repair the ugly and create the good.

One of the goals of regular code review is to fix mistakes, improve code quality and identify missing best practices. Security code review adds the spotting of missing secure coding practices. These are also known as software defences or countermeasures (in Threat Modelling). 

Next we will go shortly through some of the most important secure practices in coding.

## KISS principle

In layman terms this is the _Keep It Simple, Stupid_ principle because the likelihood of a greater number of vulnerabilities increases with the complexity of the software architectural design and code.

By keeping the software design and implementation details simple, the attack-ability or attack surface of the software is reduced.

So, keeep it simple: small footprint, few dependencies, no fancy hacks.

Complexity makes security easy to ignore and fail. If there are too many separate tools and processes included in properly securing a function, they won’t all be followed
* Reuse components that you know to be trusted.
* Avoid complex architecture and coding with double negatives.

## Defense in Depth

While we’re making security as simple as possible, we need to practice ‘defense in depth’, too. 
It’s a balance that needs to be weighed by the various risks posed.
The principle of defense in depth is all about structuring our defense in multiple layers in order to minimize the number of holes in our application (attack surface).

The idea behind defense in depth is that if one security layer fails, another one will be there to stand against subsequent attacks which passed through the cracks of the first layer. How many layers and which tools are required are different from case to case.

## Threat Modelling
Determining the greatest threats and risks posed by your applications is a fundamental part of secure code. You most likely won’t be able to fix all issues immediately, all the time, so identifying your most valuable assets and the most severe vulnerabilities will tell you what needs to get fixed and how quickly.
Further reading: [Guide to Threat Modelling](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ff648644(v=pandp.10)?redirectedfrom=MSDN)

## Least Privilege

A security principle in which a person or process is given only the minimum level of access rights (privileges) that is necessary for that person or process to complete an assigned operation. This right must be given only for a minimum amount of time that is necessary to complete the operation.

Limits the damage in case of exploited vulnerability.

In order to apply this principle, proper granularity of privileges and permissions should be established.

## Fail Securely

A security principle that aims to maintaining confidentiality, integrity and availability by defaulting to a secure state, rapid recovery of software resiliency upon design or implementation failure. In the context of software security, fail secure is commonly used interchangeably with fail safe, which comes from physical security terminology.

Unless a subject is given explicit access to an object, it should be denied access to that object, aka Fail Safe Defaults.

Bruce Schneier wrote it perfectly: “ When an ATM fails, it shuts down; it doesn’t spew money out its slot.”
You must live with the fact that failure is unavoidable and your application will eventually fail. And so, prepare for that time and when it fails make sure it does so without spilling out sensitive data.

* Ensuring that least privilege is applied will help in failing securely by denying unauthenticated access.
* If there is an error processing the login information, make sure your application doesn’t disclose any more information than a generic error.
* Always log the failure for further analysis to understand the error strategy and see what improvements can be made. _**!Without logging sensitive information!**_

## Separation of Duties

Also known as the compartmentalization principle, or separation of privilege, separation of duties is a security principle which states that the successful completion of a single task is dependent upon two or more conditions that need to be met and just one of the conditions will be insufficient in completing the task by itself.

## Weakest Link

This security principle states that the resiliency of your software against hacker attempts will depend heavily on the protection of its weakest components, be it the code, service or an interface.

## Positive Security

You must decide what is allowed and reject everything else. This is also known as whitelisting. Never use blacklisting, as you may overlook something.
* Never trust user input  _**!a common theme in these practices and one not to be ignored!**_
* To keep in line with the earlier practice of keeping security simple, be sure to use a whitelisting solution that will be easy for admins.

## Leveraging Existing Components

This is a security principle that focuses on ensuring that the attack surface is not increased and no new vulnerabilities are introduced by promoting the reuse of existing software components, code and functionality.

## Complete Mediation

A security principle that ensures that authority is not circumvented in subsequent requests of an object by a subject, by checking for authorization (rights and privileges) upon every request for the object.

In other words, the access requests by a subject for an object is completely mediated every time.

“All accesses to objects must be checked to ensure that they are allowed.”

Performance v/s Security issue:

Results of access check are often cached
What if permissions have changed since the last check?
Mechanisms to invalidate or flush caches after a change are often missing

## Open Design

The open design security principle states that the implementation details of the design should be independent of the design itself, which can remain open, unlike in the case of security by obscurity wherein the security of the software is dependent upon the obscuring of the design itself.

When software is architected using the open design concept, the review of the design itself will not result in the compromise of the safeguards in the software.

“The security of a mechanism should not depend on the secrecy of its design or implementation.”

If the details of the mechanism leaks then it is a catastrophic failure for all the users at once.

If the secrets are abstracted from the mechanism, e.g. inside a key, then leakage of a key affects only one user.

## Get Your Cryptography Right

When done incorrectly, cryptography is a waste. Making common cryptographic mistakes leads to disaster when good attackers figure out what you’re doing. Here are some do’s and don’ts for cryptography:

DON’T store cryptographic keys in the same place as the data it encrypts.

DON’T hard code cryptographic keys in the code.

DO use secure key vaults to store cryptographic keys (Vault, AWS KMS, and Azure Key Vault).

DON’T create your own cryptographic algorithms or use broken algorithms.

DO use known good algorithms provided by your framework (AES-256, PBKDF2).

DO encrypt data at rest and in transit.

## COMMON MISTAKES |  DETECTING THEM | REMEDIATIONS

Next we'll go through some vulnerable code examples. As Java is one of the most common used languages for creating the backend of web applications, we'll use it for the purpose of distinguishing the **good** from the **bad**.

### Input Validation Flaws 

Imagine we have a web application. An attacker enters malicious data through HTML form of the input fields of
the application. The following code is vulnerable because the application accepts the values
provided by the client in an iterator and responds back to client with the attacker’s script which
leads to reflected XSS vulnerability when the request.getParameteNames method was called.
The following sample code illustrates the unvalidated input vulnerability.


```java
Iterator iter = request.getParameterNames();
while (iter.hasNext()) {
  String paramName = (String) iter.next();
  System.out.println(paramName + request.getParameter(paramName));
}
```

Remediation:

Unvalidated input vulnerabilities can be prevented either by accepting the valid data and rejecting
everything else such as creating a whitelist of the legitimate input characters, cleaning the input or
rejecting the entire input.

* Rejecting the input:

 The following code is used as whitelist input validation by accepting specific character patterns and
 rejecting everything else as a part of servlet request call

```java
String input = request.getParameter("input");
String characterPattern = "/ [^A-z]/";
if(!input.matches(characterPattern)){
  System.out.println(“Invalid Input”);
}
```

* Cleaning the input:

The following code is used as input validation by accepting the input and cleaning the malicious
characters by replacing with a space.

```java
String filterPattern = "[<>{}\\[\\];\\&]";
String inputStr = s.replaceAll(filterPattern," ");
```

### Cross-Site Scripting Vulnerability

The input from the user is sent as part of the response to the client as a reflected script which can lead to a phishing attack. 
Also the malicious script can be injected in the database as stored form so that whenever the page is accessed the injected
script is executed, we can have something like `<script>alert(document.cookie)</script>`

```html
<input name="input_name1" value="input_value"/>
```

Imagine an attacker would make a POST request with a form that has that input with a value of `asfg"><script>alert(1)</script>`

Remediation:

To prevent XSS attacks, it is important to focus on the areas where application code returns output to
a user (client). It is important to identify calls that require output to be encoded.
Encoding is generally done directly before a web application or client-side script displays the data, 
and many programming languages have built-in functions or libraries which provide this encoding
(in this context, also called quoting or escaping).

Use an encoding function - scripting tags in all dynamic content are replaced with codes in a chosen character set. 
For example the following characters are reserved in HTML and must be replaced with their corresponding HTML entities,
thus avoiding to be be wrongfully interpreted as markup.

* `"` is replaced with `&quot;`
* `&` is replaced with `&amp;`
* `<` is replaced with `&lt;`
* `>` is replaced with `&gt;`

So, on the backend side (assuming a jsp page with a html form is served) we should have:
```html
<input name="input_name2" value="${fn:escapeXml(input_value)}">
```
where `input_value` would be the value received by the server through the form in the POST request and then sent back to the client through a jsp page that spills it into html.

## Denial of service

Denial of service vulnerability in the code can be identified in the areas where resource consumption
or the places where attacker can disrupt the services to the legitimate users. Unreleased Resources
causes Denial of Service vulnerability. Denial of service attacks cause a Web application to fail by
causing the application to shut down or by consuming the available resources. Identify the calls like
System.exit() to prevent from DOS. The exit method forces termination of all threads in the JVM
which leads to the DOS for the legitimate user.

```java
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery();
Stmt.close();
```

The remediation for the above example is to release resources in a finally block. 
If, the statement objects in the above program won’t be closed frequently then the 
database will run out of available resources and not be able to execute any more SQL
queries.
The above vulnerable program can be rewritten as follows:

```java
Statement stmt;
try {
  stmt = conn.createStatement();
  stmt.executeQuery();
}
finally {
  if(stmt != null){
try{
  stmt.close();
} catch(SQLException e) {
}
} catch(SQLException e) {
}
```

##  Improper Cookie Management

Improper Cookie management leads to cookie poisoning and privilege escalation vulnerabilities in the
application. The following vulnerable code set the cookie as persistent and stored in the local system
for one hour.

```java
public class SetCookie extends HttpServlet {
   public void doGet () {
       Cookie cookie = new Cookie("Session Cookie” + value);
       cookie.setMaxAge (3600);
       response.addCookie (cookie);
   }
}
```
The cookie values life time should be small time period and should be encrypted with efficient
algorithms so that it can’t be readable by anyone

## _**More Examples of GOOD vs BAD code in Java**_

[Never hard code sensitive information](https://wiki.sei.cmu.edu/confluence/display/java/MSC03-J.+Never+hard+code+sensitive+information)

[Properly encode or escape output](https://wiki.sei.cmu.edu/confluence/display/java/IDS51-J.+Properly+encode+or+escape+output)

[Prevent code injection](https://wiki.sei.cmu.edu/confluence/display/java/IDS52-J.+Prevent+code+injection)

[Create files with appropriate access permissions](https://wiki.sei.cmu.edu/confluence/display/java/FIO01-J.+Create+files+with+appropriate+access+permissions)

[Do not log unsanitized user input](https://wiki.sei.cmu.edu/confluence/display/java/IDS03-J.+Do+not+log+unsanitized+user+input)

[Do not allow exceptions to expose sensitive information](https://wiki.sei.cmu.edu/confluence/display/java/ERR01-J.+Do+not+allow+exceptions+to+expose+sensitive+information)

[Sanitize untrusted data passed to the Runtime.exec() method](https://wiki.sei.cmu.edu/confluence/display/java/IDS07-J.+Sanitize+untrusted+data+passed+to+the+Runtime.exec%28%29+method)

[Canonicalize path names before validating them](https://wiki.sei.cmu.edu/confluence/display/java/FIO16-J.+Canonicalize+path+names+before+validating+them)

[Do not use an empty infinite loop](https://wiki.sei.cmu.edu/confluence/display/java/MSC01-J.+Do+not+use+an+empty+infinite+loop)


You can look here for further reading and more **_good_** vs _**bad**_ examples in Java or other languages like C, C++, Perl, Android
[Secure Coding Standard for Java](https://wiki.sei.cmu.edu/confluence/display/java/SEI+CERT+Oracle+Coding+Standard+for+Java)

[CERT Secure Coding](https://wiki.sei.cmu.edu/confluence/display/seccode/SEI+CERT+Coding+Standards)


