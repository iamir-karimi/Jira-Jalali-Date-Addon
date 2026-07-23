# Jira Jalali Date Addon

Jira Jalali Date Addon is a lightweight Persian/Jalali date enhancement add-on for Jira Server and Jira Data Center.

This add-on improves the Jira date experience for Persian-speaking teams by adding Jalali date display and a Persian date picker while keeping Jira's internal Gregorian date values compatible with Jira workflows, boards, issue fields, work logs, and reports.

## Features

- Jalali date picker integration for Jira Server and Data Center
- Persian date display for supported Jira date fields
- Jalali date support in the Log Work dialog
- Jalali to Gregorian conversion before Jira form submission
- Dynamic dialog support
- RTL and Persian typography support
- Bundled IRANYekan variable fonts
- Pivot Report compatibility mode
- Reports and Timesheets safe mode
- Capacity Tracker and eazyBI safe mode

## Compatibility

Tested with:

- Jira Server / Data Center 11.3.1
- Pivot Report for Jira
- Reports and Timesheets
- Capacity Tracker
- eazyBI report pages

The add-on avoids modifying reactive report tables and stores Worklog dates using Jira-compatible Gregorian values so time logs can be included in Pivot Report date ranges.

## Current Version

`1.2.5`

## Installation

1. Open Jira Administration.
2. Go to Manage apps.
3. Disable or uninstall the previous version.
4. Upload `jira-jalali-addon-1.2.5.jar`.
5. Hard refresh Jira using `Ctrl + Shift + R`.
6. Verify the following message in the browser console:

````text
[FMA Jalali] Persian Jira date picker loaded v1.2.5.

6. Open the browser console and check that the add-on has loaded.

## Build from Source

Requirements:

- Java
- Maven
- Atlassian Plugin SDK or a compatible Maven setup

Build command:

```bash
mvn clean package
````

The final installable Jira add-on file will be generated inside:

```text
target/
```

## Font Notice

This repository does not redistribute commercial Persian fonts.

If you have a licensed Persian font such as IRANYekan, you can place the font files inside:

```text
src/main/resources/fonts/
```

Recommended file names:

```text
IRANYekanXVF.woff
IRANYekanXVF.woff2
```

Then rebuild the add-on.

## Important Notes

- Jira internally still stores dates in Gregorian format.
- This add-on only improves the user interface and Persian/Jalali date experience.
- It is recommended to test the add-on on a staging Jira instance before installing it on production.

## Author

Created by AmirHossein Karimi
Website: https://iamirs.ir/

Vendor: Fakharei Marketing Agency

## Repository

https://github.com/iamir-karimi/Jira-Jalali-Date-Addon

## License

This project can be published under the MIT License, unless you choose another license.
