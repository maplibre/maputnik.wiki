> :warning: Currently there is no CLI provided with the [releases](https://github.com/maputnik/editor/releases), [v1.0.1](https://github.com/maputnik/editor/releases/tag/v1.0.1) was the last one.
>
> :question: For further information see [issue #360](https://github.com/maputnik/editor/issues/360).

The Maputnik CLI is a Golang based cross platform executable.
This binary packages up the JavaScript and CSS and embeds it in the program for easy distribution. It also allows exposing a local style file and work on it both in Maputnik and with your favorite
editor.

## Install

You can download a single binary for Linux, OSX or Windows from [the latest releases of **maputnik/editor**](https://github.com/maputnik/editor/releases/latest).

## Usage

Simply start up a web server and access the Maputnik editor GUI at `localhost:8000`.

```
maputnik
```

Expose a local style file to Maputnik allowing the web based editor
to save to the local filesystem.

```
maputnik --file basic-v9.json
```

Watch the local style for changes and inform the editor via web socket.
This makes it possible to edit the style with a local text editor and still
use Maputnik.

```
maputnik --watch --file basic-v9.json
```

## Video


**:video_camera: https://youtu.be/vCFsrwocE9s**

[![Edit local Style JSON with Maputnik](https://j.gifs.com/JZK8yg.gif)](https://youtu.be/vCFsrwocE9s)

## Other Resources

- Using the Maputnik CLI with OpenMapTiles: http://openmaptiles.org/docs/style/maputnik/