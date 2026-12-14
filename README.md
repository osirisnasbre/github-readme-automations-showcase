[Portfolio](https://github.com/osirisnasbre)  /  [GitHub](https://github.com/users/osirisnasbre/projects/10)

# GitHub README Automations

[See the live profile](https://github.com/osirisnasbre)

Two independent services share one README. A scheduled job builds the statistics and repository directory. A playback service renders the Spotify cassette whenever the image is requested.

![Commits by hour from the live profile](https://raw.githubusercontent.com/osirisnasbre/osirisnasbre/main/assets/profile-commit-hours-full-axis.svg)

## Every six hours

At **00:00, 06:00, 12:00 and 18:00** in São Paulo, a systemd timer starts the Python generator.

1. GitHub GraphQL and REST queries collect repository activity, language totals and public project links.
2. The generator renders SVG charts for languages, commit patterns and streaks. It ranks projects by stars, recent activity and source size.
3. Public projects supply the directory categories. Repositories without a category appear under **Other**. The job publishes changes only when the generated files differ.

A public showcase can link to a project whose source is private. The ranking cards identify which repository supplied the numbers. Each showcase description is still written by hand.

## While music plays

The cassette displays the album cover, track, artist and album. When playback stops, the reels stop and the label shows the last activity. Pillow handles the artwork and animation.

## Avoiding self-counts

The view counter measures image requests, including repeat visits. The renderer reads the stored count without incrementing it. Activity calculations also exclude the profile's scheduled statistics commits.

The toolkit includes a separate README gallery builder for browsing profile examples.
