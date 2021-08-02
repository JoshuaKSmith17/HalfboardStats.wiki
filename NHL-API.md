The following is useful information for working with the NHL API.  <a href="https://github.com/dword4/nhlapi">dword4</a> provides a useful guide to get started.  Additional notes are a little more specific to this project.

- url entry point:  https://statsapi.web.nhl.com/api/v1
- First player record ID:  8444850

## parameter chaining

Parameters can be chained together with the API.  For example, you can request a list of teams using "?teamId=" and you can also use "?expand=team.roster" to get the full roster of every team in one request.  In order to do this, you need to use the "&" symbol between each parameter.  The final parameter chain for the above example would look like this: "?teamId=4,6&expand=team.roster".  Notice how the question mark is not needed for each parameter.  It simply serves as the entry point for parameter parsing.

