# Jira Jalali Date Add-on 1.2.5

- Fixed the recursive Worklog picker loop that appended repeated preview messages.
- Prevented add-on generated mirror inputs from being detected as Jira date inputs.
- Added duplicate-wrapper cleanup for dynamically re-rendered Jira dialogs.
- Stopped dispatching reactive input/change events for Worklog Date Started.
- MutationObserver now ignores add-on DOM changes and scans only relevant Jira content.
- Preserved exact Jalali-to-Gregorian conversion, report safe mode, and bundled IRANYekan fonts.
