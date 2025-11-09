This is the technical writing portfolio of Vanitha Nanaiah.

# Sample of GitHub's REST API documentation
## Introduction
> What is GitHub's API?
> Github's API is used to build scripts and applications that automate  processes, integrate with GitHub and extend GitHub. Each REST API endpoint is documented individually. 

## Getting started with the REST API
### Using GitHub CLI

 > 1. Install GitHub CLI on macOS, Windows, or Linux. 
 > 2. Run the following command from the terminal to authenticate.  
`gh auth login`
 > 3. Select the authentication site.
* If you access GitHub at GitHub.com, select GitHub.com.
* If you access GitHub at a different domain, select Other, then enter your hostname (for example: `octocorp.ghe.com`).
> 4. Your Git credentials are automatically stored for you when you choose HTTPS as your preferred protocol for Git operations and answer "yes" to the prompt asking if you would like to authenticate to Git with your GitHub credentials. This can be useful as it allows you to use Git commands like `git push` and `git pull` without needing to set up a separate credential manager or use SSH.
> 5. Make a request using the GitHub CLI api subcommand, followed by the path. Use the `--method` or `-X` flag to specify the method.  
This example makes a request to the "Get Octocat" endpoint, which uses the method `GET` and the path `/octocat`. For the full reference documentation for this endpoint, see [REST API endpoints for meta data](https://docs.github.com/en/rest/meta/meta#get-octocat).

    gh api /octocat --method GET

### Using GitHub CLI in GitHub Actions
>  GitHub CLI can also be used in GitHub Actions workflows.  
#### Authenticating with an access token 
