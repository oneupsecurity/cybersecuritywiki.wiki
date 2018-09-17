# Persistent XSS
## Risk: High

## Description

The {{TODO}} application does not encode user controlled output before {{TODO|injecting the content into HTML}}. An attacker can embed malicious JavaScript into pages, which allows for {{TODO|privilege escalation|money to be stolen|insert highest impact statement here}}.

Persistent Cross-Site Scripting (XSS) occurs when user input gets stored on a server can be evaluated as a client-side browser script. As the script is evaluated under the current user's session who is executing the script, arbitrary actions can be performed on the site under the current user's session. An attacker can therefore create a script which grants themselves administrative privileges, when the script is executed by an Administrator. Additionally, XSS can be used to modify the websites DOM to phish users and steal credentials, or attack other trusted websites.

In the {{TODO}} application, {{Explain what was vulnerable and why. If active XSS filtering was used to by the application, explain how it was bypassed.}}

The following code demonstrates where the vulnerability exists. Note on line {{TODO}}, the user controlled output {{TODO}} is not encoded for output, allowing {{TODO|string to be early terminated}}. This allows for arbitrary {{TODO|JavaScript}} to be injected into the page.


~~~
{{Place Code Snippet Here}}
~~~


## Proof of Concept

{{Explain Reproduction Steps.}}


## Recommendations

Encode output for the context it is being inserted into to prevent unintended interpretation. As there are many edge cases to consider when properly encoding output, use a templating engine which has been vetted for security issues. Ensure HTTP response `Content-Headers` are using the correct MIME type that correctly represents data being returned.

{{TODO, mention Content security policies}


## References

[OWASP Top 10-2017 A7-Cross-Site Scripting (XSS)](https://www.owasp.org/index.php/Top_10-2017_A7-Cross-Site_Scripting_(XSS))

