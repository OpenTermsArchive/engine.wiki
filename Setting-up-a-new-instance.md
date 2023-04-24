## Necessary information

- Scope of the documents:
	- Target in 3 words maximum (examples: “Largest global platforms”; “Dating apps”; “European mobility services”…)
	- Examples of targeted services
	- Jurisdiction
	- Language
	- Main document types
	- Any other focus: industry type…
- Expected number of services.
- Name of the maintaining entity.
- Branding name of the instance.

## Deployment

If self-hosted but managed by the OTA Core Team:

- Server:
	- public IP address or domain name
	- deployment [SSH key](https://github.com/ota-bot.keys) loaded in `authorized_keys`
	- username to connect with over SSH
	- user must have rights to `sudo`
- Deployment:
	- GitHub handles of individual maintainers, so we can give them proper rights.

## Core contribution facilitation

- Define instance ID.
- Create maintenance team.
- Add OTA-Bot to the maintenance team.

## Declarations

- Create a new repo from template, called `$instanceId-declarations`.
- Give write rights on the repo to the maintenance team.

You should take a look at the [template declarations](https://github.com/OpenTermsArchive/template-declarations).

### About section

- Set the description: “Declarations for $SCOPE. Maintained by $MAINTAINER.”
- Set website: https://opentermsarchive.org
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Releases”, “Packages” and “Environments”.

## Snapshots

- Create a new repo from template, called `$instanceId-snapshots`.
- Give write rights on the repo to the maintenance team.

You should take a look at the [template snapshots](https://github.com/openTermsArchive/template-snapshots).

### About section

- Set the description: “Documents snapshots for $SCOPE. Maintained by $MAINTAINER.”
- Set website: https://opentermsarchive.org
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Releases”, “Packages” and “Environments”.

### Settings

_These settings aim at minimising the otherwise overwhelming amount of information and click targets._

- [Features](https://github.com/OpenTermsArchive/dating-snapshots/settings): uncheck “Wikis” and “Projects”.
- [Actions](https://github.com/OpenTermsArchive/dating-snapshots/settings/actions): Disable Actions.

## Versions

- Create a new repo from template, called `$instanceId-versions`.
- Give write rights on the repo to the maintenance team.

You should take a look at the [template versions](https://github.com/OpenTermsArchive/template-versions).

### About section

- Set the description: “Documents versions for $SCOPE. Maintained by $MAINTAINER.”
- Set website: https://github.com/ambanum/OpenTermsArchive#exploring-the-versions-history
- Add the following tags: `terms-of-service`, `terms-of-service-agreements`, `terms-and-conditions`, `open-terms-archive`.
- Uncheck “Packages” and “Environments”.

### Settings

_These settings aim at minimising the otherwise overwhelming amount of information and click targets._

- [Features](https://github.com/OpenTermsArchive/dating-snapshots/settings): uncheck “Wikis” and “Projects”.
- [Actions](https://github.com/OpenTermsArchive/dating-snapshots/settings/actions): Disable Actions.
