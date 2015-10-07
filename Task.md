The goal is to build a small application (in any programming language) that 

1. connects to this github repository (here is a good starting point https://developer.github.com/v3/issues/)
2. enumerates all the issues (open and closed) and stores that data locally in JSON format on the local machine. In the JSON data you should store
    * the issue title
    * the issue id
    * the issue description
    * any comments
    * the time that the ticket was created
    * the status of the ticket (open/closed)
3. A second application that generates a HTML file that displays the information stored locally as JSON data. The when displaying times, they should be displayed BOTH in local time (i.e the timezone of the local machine) and also UTC time.

You can either email your solution or create a github repository with the solution