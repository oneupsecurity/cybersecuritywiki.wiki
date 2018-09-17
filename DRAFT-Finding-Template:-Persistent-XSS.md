# Persistent XSS
## Risk: High

## Description

The {{TODO}} application {{TODO|does not encode user controlled input|set correct `Content-Type` headers }} when {{TODO|injecting the content into HTML|returning user data}}. An attacker {{TODO|can embed malicious JavaScript into pages}}, which allows for {{TODO|privilege escalation|money to be stolen|insert highest impact statement here}}.

Persistent Cross-Site Scripting (XSS) occurs when user input gets stored on a server which can be evaluated as a client-side browser script. This allows arbitrary actions to be performed on the site as the current user who is executing the malicious script.  An attacker can therefore create a script which {{TODO|grants themselves administrative privileges, if the script is executed by an administrator}}. Additionally, XSS can be used to modify the websites' Document Object Model (DOM) to phish users and steal credentials, or attack other internal and external applications.

In the {{TODO}} application, {{TODO Explain what was vulnerable and why. If active XSS filtering was used to by the application, explain how it was bypassed. Include effected endpoints here}}

The following code demonstrates where the vulnerability exists. Note on line {{TODO}}, the user controlled input {{TODO}} is not encoded for output, allowing {{TODO|string to be early terminated}}. This allows for arbitrary {{TODO|JavaScript}} to be injected into the page.

From {{TODO place URL or filepath here}}:
~~~
{{TODO Place Code Snippet Here. Number lines so they can be referenced easier. Match numbers with original files.}}
~~~


Other locations in which were effected by Persistent XSS include:

{{TODO insert list/table of effected locations if multiple are found. Add a quick description for each item. Each item should have a filenames, URL, and line number of vulnerability. }}

## Proof of Concept

{{TODO Explain Reproduction Steps. If exploit was written and not to long, paste here. Otherwise add a reference. 
Paste HTTP request/response here too.}}


## Recommendations

Encode output for the context it is being inserted into to prevent unintended interpretation. As there are many edge cases to consider when properly encoding output, use a templating engine which has been vetted for security vulnerabilities. Ensure HTTP response `Content-Type` headers are using the correct MIME type that correctly represents the data being returned.

{{TODO, mention Content security policies}}


## References

[OWASP Top 10-2017 A7-Cross-Site Scripting (XSS)](https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS))

