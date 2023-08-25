# How to format songs
Songs are stored in HTML format and rendered through a WebView. When you create a song, the program will automatically generate a new song HTML file from template. (Default template is stored at `/resources/templates/song.html`).

The template contains a base layout for the song which you can freely edit, however there are some conditions to the format for the song to be displayed properly.
## Song HTML Document Specification
Take a look at this document
```html
<div class="song">
<h1 class="song-title">Hruška</h1>
<h4 class="song-author">Čechomor</h4>
<div class="song-text-wrapper short-song">
<pre class="song-text">

<span class="line" style="margin-top: -25px">
<span class="chords">      D           A             D      G   A</span>
<span class="lyrics">   Stojí hruška v širém poli, vršek se jí zelená</span>
</span>
<span class="line">
<span class="chords">       D     G    A      D           A    D</span>
<span class="lyrics">/: Pod ní se pase kůň vraný, pase ho má milá :/</span>
</span>
<br>
<span class="line smaller-br">
<span class="lyrics">   Proč má milá dnes pásete, z večera do rána</span>
</span>
<span class="line">
<span class="lyrics">/: Kam můj milý pojedete, já pojedu s váma :/</span>
</span>
</pre>
</div>
</div>
```
TODO: Add screenshot of the document above for illustration<br>
The song must be wrapped in `<div>` element that has a class `song`.

The song must have an `<h1>` element that has a class `song-title`. The text may be empty.

The song must have an `<h4>` element that has a class `song-author`. The text may be empty.
### Add a line
You can create a line of text by adding a `<span>` element that has a class `line`. Content of the line belongs inside this element.

You can create a line of lyrics by adding  `<span>` element that has a class `lyrics` to the `line` `<span>` element. Inside this element you can write the line of lyrics.

You can create a chord line by adding `<span>` element that has a class `chords` to the `line` `<span>` element. Inside this element you can write the line of chords.

An example of a line with both chords and lyrics may look like this:
```html
<span class="line">
<span class="chords">        G                     C             G</span>
<span class="lyrics">1. Když Sever válčí s Jihem a zem jde do války</span>
</span>
```
You can add an arbitrary number of such lines behind each other and they will all display as a verse.
### Verses
You can close a verse by add a `<br>` element after a `line` `<span>` element. The next `line` `<span>` element you add will appear with indentation, visually telling us it is a new verse.

Such a transition between verse may look like this:
```html
<span class="line">
<span class="chords">                        D           G</span>
<span class="lyrics">   jak válejí se líně a louskaj buráky.</span>
</span>
<br>
<span class="line>
<span class="chords">                         C            G</span>
<span class="lyrics">R: Hej hou, hej hou, nač chodit do války,</span>
</span>
```