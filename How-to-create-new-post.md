# How to Create New Post

All posts by default are located in the /posts/ directory of your website's server. The contents of this directory should follow the following hierarchy:

`/posts/%YEAR%/%MONTH%/%DAY%/%HOUR%_%MINUTE%.md`, where

- %YEAR% - the year of the post's publication (a four-digit number, for example: 2023),
- %MONTH% - the month of the post's publication (a two-digit number, for example: 07),
- %DAY% - the day of the post's publication (a two-digit number, for example: 05),
- %HOUR% - the hour of the post's publication (a two-digit number in 24-hour format, for example: 20),
- %MINUTE% - the minute of the post's publication (a two-digit number, for example: 45).

The `.md` extension at the end of the file is mandatory; otherwise, the engine will not recognize the post. If you need to hide a post, you can change the extension to any other or completely remove it.