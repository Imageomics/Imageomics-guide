# GitHub App Authentication

GitHub recommends using [GitHub Apps](https://docs.github.com/en/apps/overview) for authentication, over Personal Access Tokens (PATs). Such an App is essentially a more secure, drop-in replacement for a PAT; it generates a temporary, fine-grained token for each use, and it is not tied to an individual. In Imageomics and ABC, we use these for automated PR generation and management in our Catalog repositories (the worked example below) and for read access to repositories in the [Imageomics/repo-exporter](https://github.com/Imageomics/repo-exporter) weekly runs.

## Creating Your App for Automated Authentication in Workflows

A GitHub App is used to create a transient token with which a workflow can perform an action requiring repository permissions (e.g., creating or modifying a PR for the [Catalog tag grouping process](https://github.com/Imageomics/catalog/blob/main/docs/tag-grouping-process.md)). Much of this content follows [this guide](https://aembit.io/blog/replacing-a-github-personal-access-token-with-a-github-application/) to "create" the App (registering it), but it also outlines decisions based on [GitHub's instructions for Registering a GitHub App for an Organization](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app#registering-a-github-app):

### "Create" a Private App

For the following steps, we use the [Imageomics Catalog](https://github.com/Imageomics/catalog) Automation App as an example.

!!! info
    Only Organization Owners can complete the full process. Designated [GitHub App managers](https://docs.github.com/en/apps/maintaining-github-apps/about-github-app-managers) can perform some actions, but not installation. This process can also be completed for a personal account.

1. Navigate to `Organization settings > Developer settings > GitHub Apps`.

2. Select "New GitHub App" and give it a descriptive name such as `ORGANIZATION_NAME <Repo/Purpose> Automation App`, `Imageomics Catalog Automation App` in our example.

    !!! note
        Review GitHub's [naming requirements](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app), especially that the name must be unique across GitHub and is limited to 34 characters.

3. Describe the App, for instance:

    ```
    App for automated ORGANIZATION_NAME Catalog workflows (weekly tag-scan PR).
    ```

4. Set the Homepage URL to your GitHub Organization: `https://github.com/ORGANIZATION_NAME`.

    ***Skip all remaining sections until you get to "Webhook":***

5. Deselect the "Active" checkbox for Webhook.

6. Expand the **Repository permissions** section and set the required permissions. Scope these to your needs.
For example, the Catalog App needs the following to open and edit a PR:

    - "Contents": "Read and write"
    - "Pull requests": "Read and write"
    - "Metadata" is set to "Read-only" by default. Do not touch this.

    In contrast, [Imageomics/repo-exporter](https://github.com/Imageomics/repo-exporter) requires just "Read-only" permissions, but will be granted access to an entire org during [installation](#install-your-app), instead of limited to a signle repo.

7. When asked "Where can this GitHub App be installed?", limit installation to your org (or personal account) by selecting "Only on this account".

8. Select "Create GitHub App".

**Congratulations, you've made an App for authentication!**

 The App has no associated code, no webhooks, and is private within the Organization.

### Install your App

Follow [GitHub's Instructions to install your App in your Org](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app).

!!! warning "Important"
    During installation, be sure to choose the minimal requirements necessary. For instance, with the Catalog, choose "Only select repositories" under "Repository Access", then select your repository from the dropdown.

### Authenticate with your App

Now that the App is installed in your Org with access to your repository, you need to provide the repository with the means to authenticate your App. For this to work, the App Client ID must be [stored as a variable](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#defining-configuration-variables-for-multiple-workflows) and the App's private key as a [secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?tool=webui#creating-secrets-for-a-repository).
Together that will allow for the [Authentication as an App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation), so the workflow's actions are clearly attributed to the App.

#### Get App Identifiers

Navigate to your GitHub App settings and generate a private key ([GitHub's Instructions](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps#generating-private-keys)). This will automatically download a `.pem` file to your computer. ***Keep this secure; do not share it!*** (See also [GitHub's recommendations](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps#storing-private-keys) for managing private keys.)

Before leaving this page, copy your App's "Client ID".

#### Add App Identifiers to Repo

In your repository, navigate to `Settings > Secrets and variables > Actions`.

- Under the "Variables" Tab, create a new **repository variable**:
    - Paste your App's Client ID into the "Value" box.
    - Name the variable `APP_CLIENT_ID`.
- Under "Secrets", create a new **repository secret**:
    - Name it "APP_PRIVATE_KEY".
    - Paste your private key in the "Secret" box. Be sure to include both the header (`-----BEGIN RSA PRIVATE KEY-----`) and footer (`-----END RSA PRIVATE KEY-----`).

!!! warning "Important"
    ***Clear your clipboard after!***
    The `.pem` file can be deleted after this step if not moved to a password manager.

!!! info
    This step can also be completed using the [GitHub CLI](https://cli.github.com/), e.g., by running
    ```console
    gh secret set APP_PRIVATE_KEY < path/to/key.pem
    ```
    and similarly for the variable.
    ```console
    gh variable set APP_CLIENT_ID --body "YOUR APP CLIENT ID"
    ```
    This method has the added benefit of avoiding saving sensitive information in your clipboard.

## Using the App in Your Workflows

Basic workflow scaffold:

!!! note
    In this setup, `git push` uses the `GITHUB_TOKEN` from checkout, while `gh` commands use the App token. Pushes made with `GITHUB_TOKEN` don't trigger other workflows. If you need to trigger CI tied to pushed commits, create the App token before checkout and pass it as checkout's `token`.

    In the Catalog tag worklow example, this means that the PRs are opened by the `imageomics-catalog-automation-app` bot, but the commits on it are attributed to `github-actions` bot.

{% raw %}

```yaml
jobs:
    <job-short-name>:
        name: <JOB-NAME>
        if: JOB CONDITION # as needed
        runs-on: ubuntu-latest
        permissions:    # as needed
            contents: write
            pull-requests: write
        steps:
            - name: Checkout
              uses: actions/checkout@v7
              with:
                  token: ${{ secrets.GITHUB_TOKEN }}
            # Other steps before token needed, including dependency install
            # Add App Token Creation Step
            - name: Create App Token
              id: app-token
              uses: actions/create-github-app-token@v3
              with:
                  client-id: ${{ vars.APP_CLIENT_ID }}
                  private-key: ${{ secrets.APP_PRIVATE_KEY }}
            
            - name: STEP REQUIRING TOKEN
              env:
                  GH_TOKEN: ${{ steps.app-token.outputs.token }}    # Different from regular secret token call
                  REPO_URL: ${{ github.server_url }}/${{ github.repository }}
```

{% endraw %}

!!! info
    The default is for the App token to only grant access to the repository running the workflow. To access other repositories the App is installed on, add the `owner` key in the app creation step:
    {% raw %}
    ```yaml
    with:
        client-id: ${{ vars.APP_CLIENT_ID }}
        private-key: ${{ secrets.APP_PRIVATE_KEY }}
        owner: ${{ github.repository_owner }}
    ```
    {% endraw %}
    This will provide access to all repos the App has access to (e.g., in the case of Imageomics/repo-exporter, where it can read all org repositories). Alternatively, specify a list (as in this [GitHub Action example](https://github.com/actions/create-github-app-token#create-a-token-for-multiple-repositories-in-the-current-owners-installation)) to scope the permissions.
