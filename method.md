**Lab:Reflected XSS into attribute with angle brackets HTML-encoded**
<br>
*Link to Lab* https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded
<br><br><br><br><br>
When I entered the lab, I was greeted with a blog hosting website.
<img width="1373" height="938" alt="image" src="https://github.com/user-attachments/assets/da2c32b8-e3f2-428e-9d78-692041625cd3" />
When I inputted something into the search bar then searched for it using developer tools the string inputted showed up in this code snippet:
```

<input type="text" placeholder="Search the blog..." name="search" value="xyz">
```
This meant that the first step to a succesful XSS attack would be escaping from the quotation marks.
Therefore I tried using the payload
```
"<img src = "x" onerror="alert()">"
```
However it didn't work.
After searching google about how to escape the value tag I found a link to a post where users were discussing escaping a value tag with ```$query``` (https://security.stackexchange.com/questions/270808/is-xss-possible-in-the-value-field-of-input-tag). The user said that he tried the payload``` " onfocus="confirm(1)" autofocus="``` and nothing happened making me think that a system without the ```$query ``` may be vulnrable to it.
When I inputed the above payload into the search bar an alert was triggered and the lab was marked as complete.
