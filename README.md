# SPOTIFY LAB
#### Video Demo:  https://youtu.be/Ubt1uYNnMH8
#### Description:

Spotify Lab is a webpage that allows the user to display a Spotify playlist as a table and visualize certain information. The main features of Spotify Lab are sorting the tracks and grouping them into different categories. In this way, the user gains information that is not immediately available from Spotify.

The website asks the user for the URL of the desired Spotify playlist, then displays each song together with the artist(s), album, release date, and duration. Internally, the playlist info is retrieved using the Python library Spotify Scraper, and it is stored in a Pandas data frame. The website's logic is written in a Python script (`app.py`) that renders different HTML templates using Flask.

The sorting and grouping of the playlist are achieved with Pandas built-in methods (functions) `sort_values()` and `groupby()`, respectively.

The web features a simple style sheet: a Spotify-inspired shade of green for tables, usage of Verdana font family, and nicely bordered tables. Due to its simplicity, we decided to include the style sheet in the header of the HTML layout (rather than in a separate CSS file).

List of files:
- `app.py`
Main script that uses Flask. It consists of a function that turns the playlist URL into a data frame (`generate_df()`) and a number of routes of the web: `/` (index), `/show_playlist`, `/sort` and `/group`.

- `requirements.txt`
List of libraries used in the project. This file is conventionally included whenever using Flask.

- `layout.html`
Layout for all HTML templates. Includes CSS guidelines in the header for certain tags (`table`, `td`, `p`, `form` among others). Includes a section heading `h1` with the title 'Spotify Lab'. Also includes a bottom menu (with four options: order, group, go to playlist, and go home) that is displayed in most but not all templates (determined by a Jinja Boolean variable named `bottom_menu`).

- `index.html`
Main page where the user enters the playlist URL via an HTML form. The form input is of type URL, so generic text is not allowed. If the user submits an incorrect URL, the template `invalid_playlist` is rendered. Otherwise, the playlist info is displayed via `show_playlist.html`.

- `show_playlist.html`
Template for displaying a playlist as a table. It includes the track name, album, artist(s), release date, duration, and Spotify play count. It's rendered both when the user first enters a playlist URL and when the user sorts the tracks. Play count is only shown when sorting by play count. The names of the songs are clickable. They redirect the user to the song URL in Spotify.

- `show_groups.html`
Template rendered when the user chooses a category in `groups.html`. A value-count table is shown, similar to the result of a SQL query using 'GROUP BY'. Additionally, the songs corresponding to each value are listed below.

- `sort.html`
The user chooses how to sort the playlist tracks via an HTML form. The form includes radio buttons to choose between ascending and descending order. The tracks can be sorted by name (alphabetical order), release date, duration and Spotify play count. The play count is only shown in the `show_playlist.html` table when sorting by play count.

- `group.html`
The user chooses how to group the playlist tracks via an HTML form. The tracks can be grouped by album, year and artist. When one option (category) is selected, the template `show_groups.html` is rendered.

- `invalid_playlist.html`: error template rendered if the user enters an invalid URL in `index.html`. Includes a button to return to the home page.

Note: AI was used only occasionally and under my supervision. I used LLMs (mainly Claude's free models) in the early stages of the project to learn how to use Flask on my personal machine. More importantly, Claude suggested multiple tools (websites, APIs and Python libraries) to obtain the info from a Spotify playlist. After careful consideration I chose Spotify Scraper and I greatly simplified the code proposed by Claude (which offered a lot of customization for the user and was more sophisticated than I intended). I tried to keep the code short, simple and not as verbose as LLMs tend to be when it comes to comments and variable names. From there I coded the app using Flask entirely on my own (of course, taking inspiration from CS50's examples and problem sets). I occasionally turned to Claude to solve specific doubts about HTML and CSS.

