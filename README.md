[Portfolio](https://github.com/osirisnasbre)  /  [GitHub](https://github.com/users/osirisnasbre/projects/10)

# GitHub README Automations

[See the live profile](https://github.com/osirisnasbre)

My GitHub profile answers two questions that change at very different speeds. A visitor can see which projects I have been working on over the last month. They can also see what I am listening to right now. A six-hour delay is reasonable for the first question. By then, an entire playlist could have passed for the second.

I built two publishing paths around that difference. A scheduled Python job turns GitHub data into a collection of SVG charts and a directory of repositories. A separate service keeps an animated Spotify cassette ready to display. Both appear in the same Markdown document, and each can continue showing its last available result while the other updates.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>GitHub profile</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Scheduled reports</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Live Spotify cassette</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [How the profile comes together](#how-the-profile-comes-together)
1. [What counts as a commit](#what-counts-as-a-commit)
1. [Reading the language chart](#reading-the-language-chart)
1. [Three views of the portfolio](#three-views-of-the-portfolio)
1. [Building a directory from public projects](#building-a-directory-from-public-projects)
1. [Turning a track into a cassette](#turning-a-track-into-a-cassette)
1. [Reviewing a change](#reviewing-a-change)

</details>

## How the profile comes together

| Technology | Role |
| --- | --- |
| Python and the GitHub GraphQL API | Collect repository data, aggregate activity and render the SVG charts. |
| systemd | Run the statistics job every six hours and supervise the Spotify service independently. |
| Spotify Web API and Pillow | Read playback state, fit text and artwork to the label and render the animated GIF. |

```mermaid
flowchart TD
    A[Six-hour timer] --> B[GitHub queries]
    B --> C[Activity and language charts]
    B --> D[Project directory and rankings]
    C --> E[Versioned profile files]
    D --> E
    E --> F[GitHub profile]
    G[Spotify playback] --> H[Artwork and playback snapshot]
    H --> I[Animated cassette and track link]
    I --> F
```

The chart below is the published output of the scheduled job. It follows the same file as the chart on my profile, so the example can change as my working hours change.

![Commits by hour from the live profile](https://raw.githubusercontent.com/osirisnasbre/osirisnasbre/main/assets/profile-commit-hours-full-axis.svg)

### The scheduled path

At **00:00, 06:00, 12:00 and 18:00** in São Paulo, a systemd timer starts a refresh. The job first brings its profile checkout up to date. This matters because I also edit the profile by hand. A new biography or a rearranged section should survive the next run.

The generator collects information through GitHub's GraphQL and REST interfaces. The different requests serve different purposes. A repository inventory establishes which projects are available. Commit history supplies timestamps and line changes. Language data supplies byte counts. GitHub Projects provides the organization of the public directory.

Several collections can span more than one page. The generator follows the available pages for repositories, branches and commit histories. Language results have a second level of pagination because one repository can contain more languages than fit in its first response. Missing that distinction would give smaller language totals for precisely the projects with the widest range of source files.

After rendering, the job stages the generated files and checks for differences. If the output matches the previous version, there is no reason to create another commit. A change to the set of public categories can update the directory even when the rankings have stayed the same.

## What counts as a commit

Suppose I make a commit on a feature branch, merge it and leave the feature branch in place. Walking the history of each branch separately can encounter the same commit twice. The profile generator records commit identifiers it has already counted and skips repeated encounters. It also remembers branch tips, which avoids walking identical histories when several branches point to the same place.

The account identity matters as much as the branch. The profile looks for commits attributed to my GitHub account across the repositories it can access. It processes owned repositories before contributions elsewhere. If an identical commit appears in both groups, that order determines where the profile records it.

### A refresh should not extend a streak

An automatic update can change the number that caused the update in the first place. For example, a chart could produce a commit at midnight. If the next run treated that commit as a day of development, a quiet weekend could appear active simply because the timer worked.

The profile excludes its scheduled statistics commits from the authored activity it counts. The filter uses the profile repository and the known refresh message. That dependency is important when changing the automation. Renaming the scheduled commit deserves a corresponding review of the exclusion rule.

The view counter has a similar problem. A visitor's image request can increment the counter. The statistics generator reads the stored number through the counter's rendering mode so refreshing the graphic does not add another view. The result is still a count of requests. A returning reader can contribute multiple views, and an image cache can serve a visit without a fresh request.

### From timestamps to days

An authored timestamp is converted to the São Paulo time zone before it enters the daily totals. One commit shortly before local midnight and another shortly afterward can contribute to two different days even though only a few minutes separate them.

For the streak calculation, a day with five qualifying commits contributes one active date. The generator sorts those dates and builds runs of consecutive calendar days. The longest run supplies the record. A run ending yesterday remains current while today is still in progress, giving the author the rest of the day to continue it.

A separate count identifies the busiest date and its number of commits. This distinction makes the cards useful together. A concentrated release day can set a new daily record, while a sequence of smaller changes can produce a longer streak.

## Reading the language chart

The language chart uses the number of bytes GitHub attributes to each language across the selected repositories. The calculation adds those bytes before it computes percentages. Averaging per-repository percentages would give a small utility as much influence as a much larger application.

![Language shares by bytes from the live profile](https://raw.githubusercontent.com/osirisnasbre/osirisnasbre/main/assets/profile-languages-contiguous.svg)

Consider an illustrative pair of projects. One contains nine thousand bytes of Python. Another contains one thousand bytes of JavaScript. Each repository consists entirely of one language. Combining the byte counts gives Python ninety percent of the total. Averaging the two percentages would give each language half the chart.

The renderer shows the seven largest language totals and groups the remainder under **Other** when there are additional languages. All percentages use the complete byte total. The bars use a common linear scale, with the largest entry filling the available space. A bar half as long as the leader therefore represents half as many bytes as that leader.

This measure describes the composition of the files GitHub recognizes. It cannot tell a visitor how long a feature took to design or which language required the most debugging. A compact script can take a long time to get right, while a large stylesheet can occupy a substantial share of the chart.

## Three views of the portfolio

| Ranking | What the visitor sees | Underlying measure |
| --- | --- | --- |
| Most Starred | Stars and forks | Stars on the public repository |
| Most Active | Commits and active days | Weighted events in the last 30 days |
| Largest Projects | Source lines and historical changes | Current nonblank source lines |

### Popularity and visibility

For projects with a public presentation and private implementation, the public page is where visitors can leave a star. Its star and fork counts belong to that page. The implementation can have a very different development history.

A card's repository label identifies the visibility of the source supplying its main figures. Following the card opens a public destination. This explains how a visitor can read a private-source activity count and then open a presentation with only a handful of documentation commits. Both numbers can be correct because they describe different repositories.

### Recent activity

The activity ranking considers a rolling thirty-day window. Commits and distinct days of work contribute alongside pull requests, forks, issues and releases. The generator separates pull requests from ordinary issues so the same opening event cannot count in both groups.

An event that occurred fourteen days ago contributes half the initial weight of an equivalent event today. Within each group, repeated events have diminishing returns. A burst of commits still matters, but there is a limit to how much one kind of activity can influence the ranking. For active days, the calculation retains the most recent qualifying event on each local date.

The two numbers printed on a card are deliberately easier to read than the internal calculation. A project with fewer commits can appear above another if the work was more recent or spread across more days. The ordering is specific to this profile. GitHub does not assign these projects a quality rating.

### Current size and historical changes

The size calculation examines a snapshot of the default branch. It counts nonblank lines in recognized source files, including comments. It skips dependency directories, selected generated files, binary content and Git LFS pointer files. For the clock project, it also excludes an offline bundle that would duplicate source already present elsewhere.

The green and red figures answer a different question. They summarize additions and deletions across my authored history, with duplicate commit identifiers counted once per project. Imagine replacing the same ten lines in three successive revisions. Those revisions can contribute thirty additions and thirty deletions while the current file still contains ten lines.

The snapshot result is cached against its commit identifier. If a repository's default branch has not moved since the last refresh, the previous count can be reused. The next change to the branch gives the calculation a new snapshot to examine.

## Building a directory from public projects

The directory starts with two inventories. One lists the account's public repositories. The other lists open, public GitHub Projects and the repositories linked to each one. A category receives only the repositories that also appear in the public inventory. The profile's own repository stays outside the directory.

![Seven public project categories with repository tiles arranged in rows](docs/images/categories-archive.png)

*Historical example of the generated directory. The [live profile](https://github.com/osirisnasbre) reflects subsequent changes to the project boards.*

A single public presentation can be useful in more than one context. The iPad entry appears under **Themes** for someone exploring the visual design and under **iOS Jailbreaking** for someone interested in the system modifications. Both links lead to the same presentation. The visual label can change with the category without creating a second copy of the project.

When a public repository has no matching category, it appears under **Other**. When an open public project has no linked repository, the directory can still show a link to its board. A category with more entries than fit across the available width continues on another row.

### What stays under editorial control

I write the project descriptions individually. Creating a private repository does not publish a new presentation. The directory can discover a public showcase after I have created it and chosen what belongs there.

The generator updates marked sections inside the README. Adjacent sections, including the biography and social links, remain outside those boundaries. A newly rendered directory image gets a filename derived from its content. When I rename a category or change a label, the new address gives browsers a fresh image to request. This also helps when an older design had different dimensions.

## Turning a track into a cassette

The music service maintains a playback snapshot containing the current track, its destination, the most recent activity and the rendered cassette. A visitor requesting the image receives a prepared result. A background refresh handles communication with Spotify and prepares the next version.

The label has a fixed area for the cover and a ruled area for handwriting. Pillow fits the cover into a square and measures the title using the selected typeface. The title occupies more vertical space than the artist and album. Unusually long text is shortened to fit the available width. A title with many wide letters can reach that limit sooner than a longer title made of narrow characters.

### Keeping the artwork still while the reels move

The motion is confined to a small area in the middle of the cassette. Redrawing the entire image for every frame would repeatedly process identical lettering, artwork and plastic surfaces. It could also introduce small changes in color from one frame to the next.

The renderer prepares a shared palette for the cassette and its label. It allocates 191 entries to the base image and 64 to the label, leaving one entry for transparency. The cover and text are placed on a common frame. For each frame of the source animation, the renderer takes the moving reel area, maps it to the shared palette and inserts it into a copy of the prepared base.

The output retains the source frame durations and loops continuously. The transparent palette entry preserves the rounded corners. When playback stops, a stationary version shows the most recent activity instead of leaving a previous song spinning indefinitely.

### Why a song change can take a moment

The service normally reuses a playback reading for about twenty-five seconds. If Spotify asks it to wait longer, it honors the requested delay. The browser or an image proxy may also keep an earlier response. A viewer can therefore see a short delay between changing tracks and seeing the new label.

The image and its click target are separate requests. Clicking the cassette asks the service for the current track and redirects to Spotify. If playback has advanced since the image was loaded, the destination can be newer than the visible artwork. With no active track, the link falls back to Spotify's home page.

## Reviewing a change

I use a few concrete questions to check whether a change has preserved the meaning of the profile.

- **Counting.** If two branches share a commit, does it appear once in the authored total? Does a scheduled refresh leave the streak unchanged?
- **Visibility.** Can every directory entry be opened by a visitor? Does a private-source card still point to its public presentation?
- **Rendering.** Do long names fit, do both color schemes remain legible and does an updated image have a fresh address where needed?
- **Playback.** Does a long track title stay inside the label? When playback stops, do the reels stop as well?

The repository also contains a separate gallery builder for comparing README examples. It gathers and organizes references independently of the scheduled publisher. That separation lets me explore a different layout without changing what visitors see on the live profile.
