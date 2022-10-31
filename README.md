# Unit-8-Project-Pen-Testing-Live-Targets-ID#48492
Total hours= 32


1. Username Enumeration: A careless developer mistake has created a username enumeration vulnerability. Determine which color has the vulnerability. You can use the existing username "jmonroe99" as a test. Next, figure out what mistake the developer made.

![user_enumeration111](https://user-images.githubusercontent.com/88735919/198906116-fa7a289e-da3e-4b3e-acc6-dc9f22c423f2.gif)


GREEN (Error displayed is not BOLD when non-existant user tries to log in USERNAME field)



2. Insecure Direct Object Reference: One of the three sites is missing code which would prevent some sensitive information from being made public. Determine which color has the vulnerability. Then, figure out what the other two sites did correctly to prevent the information leak.

![insecure_direct_object_reference](https://user-images.githubusercontent.com/88735919/198918334-9729072f-d7ef-450b-9892-1af861bc863c.gif)
RED has the vulnerabilitie about the same salesperson.

3. SQL Injection: Most of the data input received by these websites is being sanitized properly. However, one of the three sites has one place where the input is not being sanitized before being used in an SQL query. Determine which color has the vulnerability.

![sql_injection](https://user-images.githubusercontent.com/88735919/198912058-113b3aa9-0d81-4191-b1a8-fcbaf3d430a8.gif)
BLUE received the SQL injection.

4. Cross-Site Scripting: All three sites do a good job of protecting against a reflected XSS attack. However, one of the sites has a mistake which leaves the site vulnerable to a stored XSS attack. A reflected XSS attack would be easy to reveal, while a stored XSS does not provide instant feedback. You will need to log into the admin area and look through the CMS in order to "spring the trap" and find out if your attack succeeded. Determine which color has the vulnerability. Remember, others will be attacking these sites alongside you. Use your name in the XSS so that your results won't be confused with anyone else's (example: <script>alert('Mallory found the XSS!');</script>).

![cross-site-scripting](https://user-images.githubusercontent.com/88735919/198907741-b9a72ebf-bbc7-4ce1-ad4d-4000635c549a.gif)
GREEN has the vulnerability.




5. Cross-Site Request Forgery: One of the three sites does not have CSRF protections on the admin area. A clever attacker could design a form which would automatically submit form data to the staff area and take advantage of a logged in user's access permissions. Be the attacker and design a form which will make a change to the spelling of some database content. (For example, change the first user from "James" to "Jim", or change "Alabama" to "Alabamaaaa"). Then point the form action at each of the three sites to find out which color has the vulnerability. Do not neglect to be stealthy with your form—your unsuspecting, logged-in admin should neither see the form nor the results of the form submission.

![cross_site_request_forgery](https://user-images.githubusercontent.com/88735919/198915543-08e0418e-138d-4b39-97d2-e25d2230c028.gif)
RED has the vulnerability

6. Session Hijacking/Fixation: Two of the three websites expire their active sessions and require users to re-login every 30 minutes. That is probably too aggressive for the real world, but it is better than the third site which allows sessions to be a year old, and never regenerates the session ID, even when the user agent string changes. This makes it vulnerable to both session hijacking and session fixation attacks.
There are many ways an attacker could get or set the session ID in the real world (XSS, sniffing WiFi packets, etc.). For this exercise, a
 PHP script has been provided to help you, "public/hacktools/change_session_id.php". You can load this script to find out the current session ID or to set it to a new one.



![hijacking_session](https://user-images.githubusercontent.com/88735919/198910004-9368abb2-0aa0-460a-8bf4-8899be1c21d2.gif)
Burp was able to check the token at RED
