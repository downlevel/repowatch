# GitHub access

RepoWatch reads data for **one GitHub user or organisation per installation**. It needs a
token with read access to the repositories it monitors.

## Creating the token

Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new)
for the account you monitor, granting access to all intended repositories or selecting them
explicitly. Discovery still lists public repositories; use `EXCLUDE_REPOS` to skip
repositories outside your token access. Start with **Administration: read** for traffic and **Metadata: read**.
Your GitHub identity must also have the repository access required by the traffic API;
setting a token permission does not grant access your account lacks.
[GitHub traffic API documentation](https://docs.github.com/en/rest/metrics/traffic).

RepoWatch uses read requests; do not grant write access just to obtain traffic or star
counts. If a section returns an access error, inspect the collector logs and that endpoint's
permissions. A token may also need organisation approval before it can access its repositories.

## Stargazer names (optional)

RepoWatch attempts the listing with the main token, or with `GITHUB_STARS_TOKEN` when
explicitly configured. If access is denied, it falls back to daily star counters without
names. GitHub documents listing restrictions for admins and collaborators and more than one
accepted permission set, including Metadata read; write access is not an unconditional
requirement. Check the
[current endpoint documentation](https://docs.github.com/en/rest/activity/starring#list-stargazers)
before changing permissions. A separate token is used only for the stargazer listing.

## Keeping secrets private

Keep `.env` private and out of Git. The Docker dashboard container does not receive the
GitHub token; the collector does. Optional PyPI collection contacts pypistats.org.
