# Frontmatter & Date Formats

Templates for periodic notes have a consistent pattern for frontmatter content. Each template sets up date variables here to use within the frontmatter and for navigation (breadcrumbs). These formats may be changed to the user's preference but must be changed for all templates to keep automatic link creation working. Additionally, some plugin settings may need to be changed for consistency. 

I use a standard `YYYY.MM.DD - ddd` format for periodic note titles, templates, and journal entry links. This is purely to remain consistent with my offline journal formatting.

# Block Labels

Many of these templates use block labels (e.g., `^notes-link`, `^20220802`). Some labels must have a blank line preceding to capture an entire list. Ensure that edits to templates or generated files do not change this spacing, or pages may not display the expected information.

# Icons

The use of icon shortcodes is for visual appeal and identifying sections quickly. These shortcodes can be removed if the user does not want to include the [[icon-shortcodes plugin|Plugins#obsidian-icon-shortcodes]].

# Periodic Notes

## Daily

see [21-daily.md](../blob/main/99-templates/21-daily.md?plain=1)

### Data Tracking (user prompting)

A user prompt helps maintain data continuity for daily sleep tracking. Other data tracking values can be added manually after file creation as needed. I always sleep, so this prompt is always relevant.

### Navigation (Breadcrumbs)

I opted to create journal navigation links in the template rather than use the Breadcrumbs plugin. I had trouble getting that plugin to work with my date format, so I stopped trying. I use an explicit path to the pages so that creating a new page from the navigation link would put the files in the correct location.

### Event Data

Event data is pulled from the appropriate monthly file for the given day. This matches the practice of creating a monthly spread in my offline journal while taking advantage of digital features.

### Tasks

Tasks queries are wrapped with admonitions to provide visual separation and the ability to collapse sections at user discretion. In the following example, the `+` defaults this admonition block to open (a `-` would set the default behavior to closed):

```
> [!overdue]+
```

Task section query details (dates are relative to page title):
| Section Title| Criteria | Admonition Type|
| --- | ---| ---|
| Overdue | not done<br>task due date yesterday or before<br>exclude tasks in template files | overdue|
| Due Today | not done<br>task due today<br>exclude tasks in template files | unfinished|
| Due Soon | not done<br>task due in next week (exclude today)<br>exclude tasks in template files | due-soon|

### Notes

This section is intended for all daily note entries and tasks. Weekly pages reference this section.

## Weekly

see [22-weekly.md](../blob/main/99-templates/22-weekly.md?plain=1)

## Monthly

see [23-monthly.md](../blob/main/99-templates/23-monthly.md?plain=1)

## Quarterly

see [24-quarterly.md](../blob/main/99-templates/24-quarterly.md?plain=1)

## Yearly

see [25-yearly.md](../blob/main/99-templates/25-yearly.md?plain=1)
