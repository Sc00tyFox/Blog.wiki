Previously, the text of a post in the feed was limited to the number of lines specified in the config, but these lines could contain a lot of text, which took up a lot of space in the feed.
Now an overflow limit is added - this is a specified integer number of characters, exceeding which the text in the lines will be additionally trimmed.
This parameter depends on the number of displayed lines, if it is equal to 0 - the system will not take into account the overflow, as the post will be displayed in full in the feed. If the value of the overflow limit is 0 - the display of the post in the feed will be the same as before introducing this function.

The principle of the overflow system:
Let's suppose you have a limit on the number of lines in a post in the feed equal to 3.
If the number of characters in the first line out of three exceeds the set overflow limit value in the config - the number of lines in the post in the feed will be reduced from three to one (if your limit is greater than 3, regardless of the value but non-zero - the number of lines will always be reduced to 1), and the number of characters in this one line will be equal to half of the overflow limit set in the config.

If the number of lines in a post feed is three, because the first one is small, but the second and/or third lines are longer, then the next line after the first one, which has the largest number of characters, greater than or equal to the maximum number of characters from the config, will also be truncated as described above, and it will be the last line of the post, with the remaining lines after it being truncated.

If the number of lines in a post feed is two and the combined text of these lines exceeds the overflow limit, then the last line (second line) will be reduced by half. But if there are indications of the presence of a Markdown tag in it, the line will simply be deleted to avoid breaking the Markdown render.

If the number of lines in a post feed is more than two and their combined number of characters is equal to or exceeds the overflow limit, then the line and all subsequent lines after it will be deleted if the sum of its characters combined with the sum of characters in the previous lines equals or exceeds the set overflow limit.

Also, videos that are added from other resources such as YouTube will be rendered in an <iframe>. However, if the video is added from the web server's local file system, it will be immediately rendered as a video tag.