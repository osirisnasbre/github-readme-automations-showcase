[Portfolio](https://github.com/osirisnasbre)  /  [GitHub](https://github.com/users/osirisnasbre/projects/10)

# GitHub README Automations

[See the live profile](https://github.com/osirisnasbre)

Two independent services share one README. A scheduled job builds the statistics and repository directory. A separate playback service keeps a Spotify cassette image ready for the next request.

![Commits by hour from the live profile](https://raw.githubusercontent.com/osirisnasbre/osirisnasbre/main/assets/profile-commit-hours-full-axis.svg)

## Every six hours

At **00:00, 06:00, 12:00 and 18:00** in São Paulo, a systemd timer starts the Python generator.

1. GitHub GraphQL and REST queries collect repository activity, language totals and public project links.
2. The generator renders SVG charts for languages, commit patterns and streaks. It ranks projects by stars, recent activity and source size.
3. Public projects supply the directory categories. Repositories without a category appear under **Other**. The job publishes changes only when the generated files differ.

Cards can display statistics from private repositories while linking only to public showcases. Each card identifies whether the source repository is public or private. Each showcase description is still written by hand.

## Three ways to read the same portfolio

| Ranking | Question it answers | Data source |
| --- | --- | --- |
| Most Starred | Which presentations have attracted stars? | Public repositories |
| Most Active | Where has work happened in the last 30 days? | Recent project activity and public forks |
| Largest Projects | How much source code is there now? | Current default-branch files |

The activity ranking considers commits, active days, pull requests, forks, issues and releases. A contribution made two weeks ago carries half the weight of an equivalent event today. Repeated events have diminishing returns, so one large batch of commits cannot dominate every part of the score. The cards show commits and active days.

A project's current size and its historical changes answer different questions. The size calculation counts nonblank source lines, including comments, and skips binary files and selected generated or dependency directories. The green and red totals track lines added and removed in my commits. A line rewritten several times can appear in both totals while occupying just one line today.

## Following the project boards

A repository can belong to several GitHub Projects. For example, the iPad appears under both Themes and iOS Jailbreaking. Each entry links to the same public page. The generator preserves the category-specific labels and gives a changed SVG a new image URL so an older cached card is less likely to appear.

## While music plays

The cassette displays the album cover, track, artist and album. When playback stops, the reels stop and the label shows the last activity. Pillow handles the artwork and animation.

The service keeps the current link, artwork and playback state together. That lets visitors open the track from the cassette without waiting for the next scheduled Git commit. Spotify polling and image caches can introduce a delay between changing tracks and seeing the new label.

## Avoiding self-counts

The view counter measures image requests, including repeat visits. The renderer reads the stored count without incrementing it. Activity calculations also exclude the profile's scheduled statistics commits.

The toolkit includes a separate README gallery builder for browsing profile examples.
