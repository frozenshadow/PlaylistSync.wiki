### Playlist spec
The playlist needs to be in one of the following text formats:
`txt / m3u / m3u8`

And must be placed in the music source folder (e.g. `C:\Users\username\Music`) and contain relative paths like this:
```
Mike + The Mechanics\The Living Years\01 - Nobody's Perfect.flac
Mike + The Mechanics\The Living Years\02 - The Living Years.flac
Mike + The Mechanics\The Living Years\03 - Seeing Is Believing.flac
Mike + The Mechanics\The Living Years\04 - Nobody Knows.flac
Mike + The Mechanics\The Living Years\05 - Poor Boy Down.flac
Mike + The Mechanics\The Living Years\06 - Blame.flac
Mike + The Mechanics\The Living Years\07 - Don't.flac
Mike + The Mechanics\The Living Years\08 - Black & Blue.flac
Mike + The Mechanics\The Living Years\09 - Beautiful Day.flac
Mike + The Mechanics\The Living Years\10 - Why Me.flac
```

So in the end your source directory looks something like this:
```
.
+-- Mike + The Mechanics
|   +-- The Living Years
|   |   +-- 01 - Nobody's Perfect.flac
|   |   +-- 02 - The Living Years.flac
|   |   +-- 03 - Seeing Is Believing.flac
|   |   +-- 04 - Nobody Knows.flac
|   |   +-- 05 - Poor Boy Down.flac
|   |   +-- 06 - Blame.flac
|   |   +-- 07 - Don't.flac
|   |   +-- 08 - Black & Blue.flac
|   |   +-- 09 - Beautiful Day.flac
|   |   +-- 10 - Why Me.flac
+-- playlist.m3u8
```