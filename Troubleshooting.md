A common Docker error encountered with the script is related to an error with Windows containers accessing external networks:

error: Unable to load the service index for source https://api.nuget.org/v3/index.json`
See this issue comment for suggestions on resolving this issue.

If that fix doesn't work, then disabling all of your network devices except for your active one will also work (The nuclear option 😊)