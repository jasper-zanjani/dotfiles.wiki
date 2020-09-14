#### for
Extracting audio from mp4 files in a directory. Notably:
- This example uses **brace expansion** to produce two arguments from a single string.
- The single string itself is sliced to remove the file extension, which is added again during brace expansion.
- The string is piped to `xargs` so that it can be treated as an argument.
- Quotes are escaped so that the resulting string is understood as two arguments by the `ffmpeg` command
```sh
for f in *.mp4
do 
	l=$(expr length "$f" - 4)
	echo  \"${f::$l}{.mp4\",.wav\"} | xargs ffmpeg -i
done
```
