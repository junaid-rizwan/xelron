# Part 3: Prompt Preparation

## Selected Pull Request
- **Repository:** beetbox/beets
- **Selected PR:** #3145 – Playlist Plugin
- **GitHub Repository:** https://github.com/beetbox/beets
- **GitHub PR:** https://github.com/beetbox/beets/pull/3145

---

## Repository Context

Beets Library is a music management system based on the Python programming language that is used via a command line interface to organize and tag music files. The software streamlines various processes, including tagging, naming, moving, deleting duplicates, and importing songs. One of its key capabilities is the ability to integrate with other online music databases such as MusicBrainz.

The tool primarily aims at the userbase that consists of individuals who have vast music collections to organize. As manual cataloging can be cumbersome for people with huge collections, the beets software comes in handy as it automates the entire process.

From a design perspective, the software employs a plugin architecture, whereby its core functionalities may be extended through plugins. The application can also incorporate custom commands, data processing functionalities, query systems, and import mechanisms via plugins. It employs an event-driven workflow, whereby plugins may respond to activities performed on the library.

The tool addresses the issue of how to organize the media files and ensure consistent use of metadata by performing tagging, renaming, and organizing automatically. Beets minimizes the effort involved in keeping the collection of music organized.

---

## Pull Request Description

The pull request #3145 adds a new playlist plugin into the beets project. Prior to this modification, users were unable to search and filter out tracks from an external playlist using the M3U file format inside beets command line tool. Many users tend to keep playlists outside of their beets library database and that creates a certain issue while running commands.

The PR addresses this issue through the addition of support for a custom query language that uses the playlist: prefix. If a playlist file is provided, the plug-in parses the playlist file, finds the path references to the audio files, and compares them with those existing in the beets library.

The system implementation also includes features that can use both absolute and relative paths for playlists. Options for configuration, such as playlist_dir and relative_to, will help users determine how playlists will be located.

Prior to this PR, users were required to perform manual management of the playlist-based processes independently from the beets query engine. The PR enables playlists to be incorporated entirely into filter and command processing. Users will be able to execute commands on playlists of tracks.

Documentation updates accompany the code changes, along with the addition of automated tests for testing playlist parsing logic, file path normalizations, and missing/invalid file checks.

---

## Acceptance Criteria

✓ If the user provides a query prefixed by playlist:, then the plugin needs to correctly process the corresponding M3U playlist file.

✓ The plugin should be able to deal with absolute and relative paths for playlist files.

✓ Relative paths used within playlist files need to be interpreted correctly based on the relative_to setting.

✓ Entries in the playlist that are not in the music library should be ignored instead of causing an error in the program.

✓ The plugin should map playlist entries to appropriate beets library entries.

✓ The plugin should be able to ignore unsupported lines within a playlist file.

✓ The plugin should be compatible with other parts of the beets software framework.

✓ Tests related to Unix-like and Windows-like paths need to pass.

✓ Errors when reading a nonexistent or invalid playlist file need to produce helpful error messages.

Other beets commands and plugins should keep working fine when this plugin is enabled.

---

## Edge Cases

### Edge Case 1: Non-existent Playlist Path
When the user input is a non-existent playlist path, the system needs to handle this case gracefully and inform the user about this error without crashing the application.

### Edge Case 2: Incorrect or Corrupted Playlist Entry
There might be some incorrect or corrupted entries in the playlist. It would be helpful to skip these invalid entries and proceed with valid ones.

### Edge Case 3: Relative and Absolute Paths in a Playlist
The playlist can have both relative and absolute paths at once. It will be useful to normalize each path accordingly.

### Edge Case 4: Very Big Playlists
Big playlists can negatively impact the queries. In such cases, the system needs to avoid performing the whole library scan if possible.

### Edge Case 5: Windows/Unix Path Differences
There are different path separators on the Windows/Unix platforms. It will be nice if the plugin handles both of them appropriately.

---

## Initial Prompt

You are contributing to the beetbox/beets project, which is a command-line music library manager written in Python, employing a plugin system for extensions. The project allows you to query, tag, import, and organize music libraries using metadata from external sources like MusicBrainz.

To implement the described functionality, a playlist plugin must be developed to enable searching through playlists.

It is necessary to add a new format of the query with the playlist: prefix. In case users enter a playlist file, it is required to read its M3U content, parse track paths, and search them in the beets music library.

### Requirements:
- Design a new module called playlist.py in beetsplug directory.
- Develop the PlaylistPlugin class with support from current plugin infrastructure.
- Develop a new class named PlaylistQuery based on FieldQuery.
- Support absolute and relative path for playlist files.
- Include configuration options like playlist_dir and relative_to.
- Ignores comments and invalid lines found within playlists.
- Do not halt the program on absence of tracks in the playlist.
- Use smart database queries rather than iterating through playlists manually.
- Maintain compatibility with the current query engine and command interface.

### Criteria for Acceptance:
- Queries with playlists: must provide correct results for songs from the library.
- Relative paths: must work as expected based on configuration.
- Malformed playlist entries: must be ignored without errors.
- Playlist file not found: must produce comprehensible error messages.
- Plugins and commands: must work fine as before.
- Tests: must prove Unix and Windows path compatibility.

### Edge Cases to Address:
- Playlist files missing
- Invalid or corrupted M3U entries
- Large playlists files
- Mix of relative and absolute file paths
- Path normalization across platforms

### Testing Needs:
- Include additional tests for playlist file parsing behavior.
- Check support for handling both relative and absolute file paths.
- Test invalid file paths and log messages.
- Check compatibility with existing beets queries system.
- Rerun all existing unit tests to ensure there are no regression errors.

The implementation should follow the existing coding conventions and plugin structure used throughout the beets repository.
