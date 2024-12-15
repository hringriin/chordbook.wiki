# Chordbook Wiki

## How to obtain the Chordbook?

### Default Chordbook

The *Default Chordbook* (or Chordbook) will contain all finished songs as
Text/Lyrics and Guitar-Chords (if applicable). To obtain the Chordbook, either
download the sources, i.e. clone or download the repository and compiile it
yourself or download one of the *release versions* from the
[Releases][releases] page.


### Extended Chordbook

The *Extended Chordbook* will contain additional materials, such as tabulatures
or notes in the way that ***I*** like or happen to play each song. The Extended
Chordbook is obtainable in the very same way as the Chordbook.


### Cloning a repository

Please, we're on github - you should know things like that. If not, then this
should not be your favourite way to obtain this document.


### Download a the repository as zip file

Just click on [this link][dlzip]. It will download this repository as a zip
file. You can decompress it everywhere on your machine.


## How to compile?

### Linux

You have to have Texlive installed. As of yet, I cannot exactly tell which
packages exactly, but having all of them installed and ready seems a good
planto me ;-) Beside this minor issue, you need to have LilyPond installed, at
least version `v2.24.4`.  
This should be it and you should be good to go.

To compile the document(s) `cd` into the `Linux` directory of this repository
and type one (or more) of the following:

To compile the *Default Chordbook*:
```bash
make
```

To compile **all** *LilyPond* files (this may take a while, depending on how
many songs there are in the repository):
```bash
make lilypond
```

To compile the *Extended Chordbook* with all the written music as Notes /
Tabulatures:
```bash
make music
```

To compile the Extended Chordbook, the LilyPond files are mandatory.


### MacOs Sequoia and later

Install `Texlive`, `lilypond` via [Homebrew](https://brew.sh/) and then do the
same as under Linux.


### Windows

Yeah ... good luck buddy ;-)

Just kidding, the thing is, this document is still in beta state. I dropped the
ability to compile on Windows a while a go, because it is somewhat cumbersome
and I did not manage to put this whole darn thing into a docker container, yet
and at this point I do not care anymore, because there is
[WSL](https://learn.microsoft.com/en-gb/windows/wsl/install).



## Issues

There are no glossaries nor indexes or bibliography used to this point. This
may change in the future. The songs-package by K.W. Hamlen provides the ability
to use *special* indexes, but I cannot see any use for my current *setup* yet.

If you find errors or encounter other problems, feel free to open an informal
issue in the [issue tracker][issuetracker] in this repository. I'd like to
point out, that there may be an issue already existing regarding your concern,
so please have a look at them first. I also would like you to keep in mind,
that the content of the issue should be somewhat significant, i.e. it should
describe your concern as precise as possible.


## Contribution

I'd really appreciate, if you would like to help me with my work. To do so,
either file an informal pull request or open an informal issue or contact me
directly via [E-Mail][email].


[releases]: https://github.com/hringriin/chordbook/releases "Chordbook: Releases"
[issuetracker]: https://github.com/hringriin/chordbook/issues "Chordbook: Issue Tracker"
[email]: mailto:koester.joschka@gmail.com "Write an E-Mail to the author"
[dlzip]: https://github.com/hringriin/chordbook/archive/master.zip "Chordbook: Download repository as ZIP"
