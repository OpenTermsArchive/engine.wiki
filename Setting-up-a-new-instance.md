## Define the necessary information

- Branding name of the collection (as short as possible, examples: “Largest global platforms”; “Dating apps”; “European mobility services”…)
- Instance ID
- Languages
- Jurisdictions
- Maintainers (name, logo, url)
- Number of services
- Number of documents
- Industries (in few words, example: “Services needed to operate the Open Terms Archive engine“)

- - -

## Setup GitHub maintenance team

- [Create a new team](https://github.com/orgs/OpenTermsArchive/new-team)
- Add [OTA-Bot](https://github.com/OTA-Bot) (mandatory) and selected members to the team

- - -

## Create repositories

### Declarations

- Create a new repo from [declarations template](https://github.com/OpenTermsArchive/template-declarations), called `<INSTANCE_ID>-declarations`.
- Give write rights on the repo to the maintenance team.

#### Fill the about section

- Set the description: “Declarations for `<SCOPE>`. Maintained by `<MAINTAINER>`.”
- Set website: https://opentermsarchive.org
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Releases”, “Packages” and “Environments”.

### Snapshots

- Create a new repo from [snapshots template](https://github.com/openTermsArchive/template-snapshots), called `<INSTANCE_ID>-snapshots`.
- Give write rights on the repo to the maintenance team.

#### Fill the about section

- Set the description: “Documents snapshots for `<SCOPE>`. Maintained by `<MAINTAINER>`.”
- Set website: https://opentermsarchive.org
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Releases”, “Packages” and “Environments”.

#### Define repository settings

_These settings aim at minimising the otherwise overwhelming amount of information and click targets._

- Features: uncheck “Wikis” and “Projects”.
- Actions: Disable Actions.

### Versions

- Create a new repo from [version template](https://github.com/OpenTermsArchive/template-versions), called `<INSTANCE_ID>-versions`.
- Give write rights on the repo to the maintenance team.

#### Fill the about section

- Set the description: “Documents versions for `<SCOPE>`. Maintained by `<MAINTAINER>`.”
- Set website: https://docs.opentermsarchive.org/how-to/navigate-history/
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Packages” and “Environments”.

#### Define repository settings

_These settings aim at minimising the otherwise overwhelming amount of information and click targets._

- Features: uncheck “Wikis” and “Projects”.
- Actions: Disable Actions.

- - -

## Setup deployment

### On the server

- Connect to the server `ssh <USERNAME>@<SERVER_IP>` (the username is often `debian` or `ubuntu`)
- Create SSH key `ssh-keygen -q -N "" -f ~/.ssh/ota-deploy`
- Add public key to authorized_keys `cat ~/.ssh/ota-deploy.pub >> authorized_keys`
	- Display the public key `cat ~/.ssh/ota-deploy.pub` and keep it temporarily for the next steps
- Add private key to the SSH authentication agent `ssh-add ~/.ssh/ota-deploy.pub`
	- Display the private key `cat ~/.ssh/ota-deploy` and keep it temporarily for the next steps

Note: user must have rights to sudo

### On GitHub declarations repository settings
- Create GitHub [secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository)
	- `SERVER_FINGERPRINT`: obtained with `ssh-keyscan -t ed25519 <SERVER_IP>`
	- `SERVER_SSH_KEY`: paste the previously generated server key

### On your machine
- Create server key file `touch ~/.ssh/ssh-key-<INSTANCE_ID>`
- Fill it with previously generated server key `nano ~/.ssh/ssh-key-<INSTANCE_ID>`
- Change permissions `chmod 600 ~/.ssh/ssh-key-<INSTANCE_ID>`
- Add private key to the SSH authentication agent `ssh-add ~/.ssh/ssh-key-<INSTANCE_ID>`

### On safety box
- Add a new entry `OTA-Bot SSH key` with public and private keys attached

### On declarations repository
- Fill `deployment/inventory.yml` 
	- `<SERVER_IP>` (example: `162.19.74.224`)
	- `ansible_user: <ANSIBLE_USER>` (example: `debian`)
	- `ed25519_fingerprint: <SERVER_FINGERPRINT>` (example: `AAAAC3NzaC1lZDI1NTE5AAAAIJkjE1KIbUcoClK+iKLR5ZvmdXMD/eXWghHdenFeJz4c` obtained with `ssh-keyscan -t ed25519 <SERVER_IP>`)

- - -

## Test

### Localy

- cd `path/to/<INSTANCE_ID>-declarations/deployment`
- `ansible-playbook opentermsarchive.deployment.deploy`

### Via GitHub actions

- Check `deploy` action on declarations respository
