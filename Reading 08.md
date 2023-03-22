# Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story. Users new to RADIUS, EAP or AAA in general are encouraged to read the following standards:
  # RFC 2865 - Remote Authentication Dial In User Service (RADIUS)
  # RFC 2866 - RADIUS Accounting
  # and if working with EAP:
  # RFC 3748 - Extensible Authentication Protocol (EAP)
  # RFC 3579 - RADIUS (Remote Authentication Dial In User Service)  Support For Extensible Authentication Protocol (EAP)
  # This should provide a solid foundation in RADIUS and EAP at a protocol level.

# What should the administrator do if the ACS server fails to authenticate a user during AAA implementation? So in authenticate, the server will call the pap module again: I see a User-Password, which is what the user entered. That's nice, but I need to compare it with something. Ah! Another module added the "known good" password for this user in authorize!

# What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

# What are the benefits of using RADIUS for authentication and authorization?The radius server looks at the request and says: Hmmm... can I deal with this request? The answer to that depends on what authentication types you have enabled in the server, what the server can look up in a database, and what is in the request.The server will then start querying the modules in the authorize section

# What is RADIUS and what does it stand for? - Remote Authentication Dial In User Service (RADIUS)

# Research: What encryption algorithms does RADIUS use? Domain level authentication  and Extensible Authentication protocol (EAP)

# References
<https://wiki.freeradius.org/guide/Concepts>
<https://wiki.freeradius.org/guide/Concepts>