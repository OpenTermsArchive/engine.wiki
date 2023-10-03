## Define the necessary metadata

- Collection name (3 words maximum, examples: `Platform Governance Archive`, `France Élections`, `Dating`, `P2B Compliance Assessment`…)
- Collection ID (examples: `pga`, `France-elections`, `dating`, `p2b-compliance`…)
- Terms language (examples: `English`, `French`, `English`, `All EU languages`…)
- Service jurisdiction (examples: `EU`, `France`, `EEA`, `EU`…)
- Collection maintainer entity (name, logo, url)
- Targeted industries (examples: `Largest global social media`, `Most used social media in France`, `Dating apps`, `Platforms providing services to businesses`…)
- Number of services
- Number of documents

- - -

## Create repositories

### Declarations

- Create a new repo from the [declarations template](https://github.com/OpenTermsArchive/template-declarations), called `<collection_id>-declarations`.

#### Fill the about section

- Set the description: “Declarations for `<collection_name>`. Maintained by `<maintainer>`.”
- Set website: https://opentermsarchive.org
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Releases”, “Packages” and “Environments”.

#### Define repository settings

These settings ease the whole contribution process.

- In the `Pull Requests` section: check only the “Allow squash merging” option, and set it to “Default to pull request title and commit details”.
- Enable “Allow auto-merge”.
- Enable “Automatically delete head branches”.
- In the `Branches` section: add a branch protection rule for `main`, check “Require status checks to pass before merging” and add `validate_modified_declarations` and `validate_schema` as required status checks.
- In the `Actions` section, in the `General` submenu: enable "Allow all actions and reusable workflows".

### Snapshots

- Create a new repo from [snapshots template](https://github.com/openTermsArchive/template-snapshots), called `<collection_id>-snapshots`.
- Give write rights on the repo to the maintenance team.

#### Fill the about section

- Set the description: “Documents snapshots for `<collection_name>`. Maintained by `<maintainer>`.”
- Set website: https://opentermsarchive.org
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Releases”, “Packages” and “Environments”.

#### Define repository settings

These settings aim at minimising the otherwise overwhelming amount of information and click targets.

- Features: uncheck “Wikis” and “Projects”.
- Actions: Disable Actions.

### Versions

- Create a new repo from [version template](https://github.com/OpenTermsArchive/template-versions), called `<collection_id>-versions`.

#### Fill the about section

- Set the description: “Documents versions for `<collection_name>`. Maintained by `<maintainer>`.”
- Set website: https://docs.opentermsarchive.org/how-to/navigate-history/
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Packages” and “Environments”.

#### Define repository settings

These settings aim at minimising the otherwise overwhelming amount of information and click targets.

- Features: uncheck “Wikis” and “Projects”.
- Actions: Disable Actions.

- - -

## Set up the GitHub maintenance team

For collections to be included in the Open Terms Archive organisation only. For third parties, handle rights however you see fit.

- [Create a new team](https://github.com/orgs/OpenTermsArchive/new-team)
- Give it the name of the collection
- Set as avatar the collection icon from the website
- Set as description: “Maintainers of the _Collection name_ collection”
- Add selected members to the team
- Add the declarations repository to the collection team, with “Maintain” access rights
- Add the snapshots repository to the collection team, with “Triage” access rights (giving them more would enable them to corrupt data)
- Add the versions repository to the collection team, with “Triage” access rights (giving them more would enable them to corrupt data)
- Add the declarations, snapshots and versions repositories to the Bots team with “Write” access

- - -

## Setup deployment

### On the server

- Connect to the server with `ssh <username>@<host>` (example usernames: `debian`, `ubuntu`…)
- Create a new SSH key: `ssh-keygen -q -N "" -f ~/.ssh/ota-deploy`
- Add public key to authorized_keys `cat ~/.ssh/ota-deploy.pub >> ~/.ssh/authorized_keys`
	- Display the public key `cat ~/.ssh/ota-deploy.pub` and keep it temporarily for the next steps
- Add private key to the SSH authentication agent `ssh-add ~/.ssh/ota-deploy` (start the ssh agent before if necessary `eval \`ssh-agent -s\``)
	- Display the private key `cat ~/.ssh/ota-deploy` and keep it temporarily for the next steps

Note: user must have the right to `sudo`.

### On GitHub declarations repository settings

Create the following [secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository):

- `SERVER_FINGERPRINT`: obtained with `ssh-keyscan -t ed25519 <host>`
- `SERVER_SSH_KEY`: use the previously generated server key

### On your machine

- Create server key file: `touch ~/.ssh/ssh-key-<collection_id>`
- Fill it with previously generated server key: `nano ~/.ssh/ssh-key-<collection_id>`
- Change permissions: `chmod 600 ~/.ssh/ssh-key-<collection_id>`
- Add the private key to the SSH authentication agent: `ssh-add ~/.ssh/ssh-key-<collection_id>`

### On declarations repository

Fill `deployment/inventory.yml`:

- `<host>` (example: `162.19.74.224`)
- `ansible_user: <username>` (example: `debian`)
- `ed25519_fingerprint: <server_ssh_fingerprint>` (example: `AAAAC3NzaC1lZDI1NTE5AAAAIJkjE1KIbUcoClK+iKLR5ZvmdXMD/eXWghHdenFeJz4c` obtained with `ssh-keyscan -t ed25519 <host>`)

- - -

## Test

### Locally

- `cd <path/to/><collection_id>-declarations/deployment`
- `ansible-playbook opentermsarchive.deployment.deploy`

### Via GitHub Actions

- Check that the `deploy` action ran properly on the declarations repository.
