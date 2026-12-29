# Task Description

<!-- markdownlint-disable MD029 -- list numbers are requirement IDs -->

A simple ticket system is to be implemented. It should allow customers to
create tickets. A group of agents should then be able to work on these
tickets. All agents should have access to the complete history.

## Requirements

### General

1. The application only needs to manage one tenant or one project.
   Multiple ticket systems on the same server are not required.
2. The application should run on Windows and Linux.
3. IE 11 as well as the current versions of Firefox, Chrome and Edge should
   be supported. The easiest way to meet this requirement is to
   avoid fancy JavaScript/CSS "gimmicks". ;-)

### Security

7. The website should only be accessible via HTTPS.
8. Access for agents should be protected by username and password.

<!-- keeps the original numbering: there is no requirement 9 -->

10. Passwords must not be stored in plain text.
11. "Salting" should be used.
12. All login credentials are to be stored in one shared file.

### Ticket

13. A ticket contains
    - a unique identifier uuid
    - a subject
    - the status of the ticket (open; in progress; closed)
    - the identifier of the agent, if the status is "in progress"
    - a series of entries
14. An entry contains
    - the date of creation
    - either the customer's email address or the agent's name
    - the text of the entry

### Ticket Creation via a Web Page

15. It should be possible to create a ticket via a web page.
16. Creating a ticket should be possible without authentication.
17. The following should be captured:
    - email address
    - subject line
    - the actual text of the ticket

### Email Reception via a REST API

A service is to be implemented later that uses one or more email accounts for ticket creation. It should poll an email account and feed all incoming messages into the ticket system. This email polling service
itself is not part of this task.

18. There should be a function through which an external service can
    submit messages.
19. The function should have the following parameters:
    - sender email address
    - subject line
    - the actual text of the message
20. When called, it should check whether the message relates to an already existing ticket.
21. If a ticket is found,
    - the message should be added to it as a new entry.
    - and if the ticket has the status "closed", it should be reset to "open".
22. If no existing ticket is found, a new ticket should be created from the received message.
23. There should be a simple command line tool that can be used to send
    messages to the server.

### Email Sending via a REST API

A service is to be implemented later that uses an email account for
sending messages. It should request the emails to be sent from the server,
send them and then confirm that they were sent. This email sending service itself is not part of this task.

24. There should be a function through which all emails that still need
    to be sent can be retrieved.
25. There should be a function through which an external service can
    tell the server which emails it has sent.
26. Email ping-pong (out-of-office replies or similar) should be prevented.
27. There should be a simple command line tool that prints the messages
    to be sent to the console.

### Working on Tickets

28. Tickets should be worked on exclusively via a web page.
29. Agents should be able to take over a ticket.
30. Agents should be able to view all tickets that no agent has taken over yet.
31. After taking over a ticket, agents should also be able to release it, so that
    another agent can take it over.
32. An agent should be able to assign a ticket to another agent.
33. When an agent comments on a ticket, they should be able to choose whether the comment is sent to the customer or is only visible to other agents.

### Storage

34. Tickets, together with their complete history, should be stored in a file in the
    file system.
35. Not all tickets should be stored in one shared file.
36. Suitable caching should be implemented, i.e. not all files should be read again on every request.

### Configuration

37. Configuration should be done entirely via startup parameters.
38. It must be possible to set the port via a flag.
39. Hard-coded absolute paths are not allowed.

### Operation

40. If the application is started without arguments, a sensible default should be chosen.
41. Folders that are needed but do not exist should be created if necessary.
42. The application should support HTTPS and the required certificates, but it can be assumed that suitable certificates will be provided. For your tests you can use a
    "self-signed" certificate. It is not necessary to create certificates or the like at runtime. A Let's Encrypt integration is not required either.

## Optional Requirements

### Vacation Mode

43. An agent can be in a "vacation mode".
44. If an agent is in this mode, no ticket can be assigned to them.

### Merging Tickets

45. It should be possible to merge two tickets into one ticket.
46. All entries of a second ticket should be added to one ticket.
47. The second ticket should then be deleted.
48. This should only be possible if both tickets have the same agent.
