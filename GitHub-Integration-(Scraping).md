Scraping the GitHub repository is done through the use of a Django [management command](https://docs.djangoproject.com/en/dev/howto/custom-management-commands/), which can be found [here](https://github.com/aggie-coding-club/club-website/blob/master/server/github/management/commands/scrape_github.py). 

This command, from a high level, does the following:

1. Retrieves the [GitHub personal access token](https://blog.github.com/2013-05-16-personal-api-tokens/) and GitHub service account username from the pre-declared [environment variables](https://en.wikipedia.org/wiki/Environment_variable).
    - These values are transformed by the command into request headers, used for authenticating each request sent to the GitHub API. Without these values, **no queries will be valid**.
2. Makes a POST request to [GitHub's v4 API](https://developer.github.com/v4/). The POST request body contains GraphQL that retrieves all of the information that we currently consider to be necessary for populating our database tables.
    - Retrieved data includes:
        - Repositories
            - description
            - The homepage URL of the repository (if the project is deployed somewhere)
            - Whether or not the repository is private (we're not going to display private repositories on a public page!)
            - The name of the repository (like for this repo, "club-website")
            - The name of the primary language involved in building the repository
            - The URL that points to the GitHub repository (for example, [this](https://github.com/aggie-coding-club/club-website/) would be the club-website's URL.)
        - Teams
            - The logins (usernames) of each of the people on the team (used for creating ManyToMany relations)
            - The URL of the GitHub avatar of this team
            - The combined slug of the GitHub team
            - The description of the team
            - The name of the team
            - The URL at which the team can be located on GitHub
        - Members
            - The GitHub user's login
            - The URL at which their GitHub avatar can be located
            - The user's GitHub bio
            - The company that this user works for
            - The user's name
            - The URL at which this user can be located on GitHub
3. Transforms the retrieved data from the GitHub API into different Django models, and saves them to the database.
    - Note that when retrieving repositories, another call to the GitHub v3 API is made to get [repository contributors](https://developer.github.com/v3/repos/#list-contributors). These are the people who have made actual changes to the GitHub repository.