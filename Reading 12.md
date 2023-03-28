# Explain the role of a Domain Controller? Windows domains provide network administrators with a way to manage a large number of PCs and control them from one place. One or more servers — known as domain controllers — have control over the domain and the computers on it.

# What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks? When a computer is joined to a domain, it doesn’t use its own local user accounts. User accounts and passwords are managed on the domain controller. When you log into a computer on that domain, the computer authenticates your user account name and password with the domain controller. This means you can log in with the same username and password on any computer joined to the domain.

# Describe how group policies are used in domains? Network administrators can change group policy settings on the domain controller. Each computer on the domain will get these settings from the domain controller and they’ll override any local settings users specify on their PCs. All the settings are controlled from a single place. This also “locks down” the computers. You probably won’t be allowed to change many system settings on a computer joined to a domain.

# In what other ways can you think of that domains could be used beyond what was presented in the reading: Like a website, where people can access from anywhere.

# Reference
<https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/>