**TL;DR:** Semantic versioning && major version == year the site served

This repository in theory hosts the ESE-Website not only for this year, but upcoming years as well.

In order to Keep track of the state of the site throughout those years it was agreed upon that git-tags are to be used to mark important milestones and snapshots of the site.

I have slightly expanded this system, resulting in the following versioning schedule and schema.

## Major versions

Each year that this repository is in service should have at least one major release.

Major version number denotes the year for which the website serves. Aka a snapshot with the version number **2015.0.0** or **2015.1.4** both served during the ESE in the year 2015.

The major release should always be the first during any given year. Aka after the first changes, introducing style or content of the upcoming year (currently 2016) have been made, the next release should be **2016.0.0** or, if it is pre-release **2016.0.0-pre0.0** where the last two digits track the pre-release versions.

Before committing changes for the new year please make sure there's an up to date release of the last year, so we always have the latest version saved.

## Minor and patch versions

The versioning in general should be semantic. Aka minor changes and bugfixes increase the patch version (*2015.9.1* -> *2015.9.2*), major and very visible changes increase the major version (*2015.9.1* -> *2015.10.1*).

## Branching

Should there be changes made to the code affecting the upcoming major version (next year) while the old one is still in service a new branch should be made, probably best named after the year it is meant for.
