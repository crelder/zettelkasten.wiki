# Zettelkasten
The following project proposes a personal knowledge management system which is robust, cheap and build to last a lifetime.

The personal knowledge management system is referred to as „system“ or „zettelkasten“ in the following text.

## Problem Statement
The project tries to solve the question „What to do with a good thought?“ in such a way that it covers two situations:
- Rediscover a thought: the assumption is, that I know that this thought exists in my system.
- Discover relevant thoughts: the assumption is, that I do not know that this thought exists in my system

## Solution requirements
The personal knowledge management system (in the following referred to as „system“) should not easily break down. Because it is a lot of work to insert own thoughts into a system. Therefor, if I know that my thoughts are not very well protected, or are not accessible after a certain time (therefor software special software must not be necessary), I will not insert the them in the first place. this leads to three  requirements:
1. Robust: the system should not easily break down and if does you as the user should be able to recover its state
2. Build to last (a lifetime, e.g. usable still in e.g. 30 years)
3. The system generates an immediate output (I do not have to enter content for one year until I experience a genuine use of the system). This keeps you motivated continuously input data, which is a time consuming task. From the last requirement a fourth requirement derives: 
4. Good input: the outcome of a system depends on the input. I have to make sure that no „bad“ input enters the system. No matter how good the system is, if you enter bad input, the system will have bad output (f(shit) = shit, independent from the systems‘ quality). Bad thoughts are not own thoughts and merely copy past of what someone else said or wrote. Good thoughts are when I got a point (of someone else) and I can describe it in my own words in a consistent prose text.

## Proposed Solution
One folder on your computer („/zettelkasten“) holds all your thoughts in form of a scan of a DIN A6 „zettel“ (in German this means „slip of paper“, there the name zettelkasten comes there from). ![zettelkasten](https://github.com/crelder/zettelkasten/blob/master/zettelkasten.png). These scans have the png-file format. It is a world wide standard for pictures.
The name of every scan contains all the metadata of that thought. Examples are
- 170105a - Entrepreneurship research, Small and medium sized companies, new ventures - Bögenhold2016.png
- 170115r - Economic growth, wealth, social conflicts - 170128h.png
- 170806a - Penrose-Stairs, Shepard-Scale - Movie Dunkirk - 170512f.png

The name has always the following format:
[ID] - [Keywords] - [Source] - [Links to other zettel]
- ID: mandatory: date + small letter
- Keywords: mandatory: Keywords, comma separated (Bilder beispiele Suchen)
- Source: optional: Books: Authors Last Name and year and page (e.g. „Welter2011 172“). Everything else:  „Conversation Alex 2017“, „Movie Matrix“. Via the source field you can rediscover a thought. E.g. „what were the thoughts that I had reading the book of Welter 2011?“, „Alex told me something interesting this year, what was it?“, „in the movie matrix was something interesting I thought about.“ (Bilder beispiele Suchen)
- Links to other zettel: optional: if you thought about another zettel while writing a new zettel, you can add the zettelnumber at the end as a link. Other zettel IDs, comma separated (e.g. „170415e, 170501a“). With a program you can find all the connections.

Consciously chosen limits
- You decide to use only one language
- You decide to use only one file format (here it is png)
- Only scans of handwritten zettel enter your zettelkasten. No txt files.

## How you enter thoughts
You write your thought on a piece of paper (e.g. consistently on DIN A6). I always use the following scheme (Bild mit Datum, Keywords, Source).

Scans are done fast and easily via the document scanner in the dropbox app (siehe Bild). The new scans are then synchronized to your computer and the copy pasted to a preparation directory called „zettel“. 

Here you name all the filenames in the above described format by looking at the meta data you wrote on the zettel. The letter of the ID you select by looking in the folder zettelkasten and zettel if there is already such an ID and assign a small letter to get a unique ID. You can also assign letter automatically by executing the program „buildIDs.py“ (see below), which saves you some monotonous work.

Zettel that have the correct file format are then copied in the folder „zettelkasten“. This folder only increases. It never decreases, because you never delete a thought. If you want to correct or change something, you write a new thought on a piece of paper and link it to the original thought. Handwritten zettel are kept in a wooden box.

## Use the zettelkasten
Test

## Supporting python programs
All programs run with python3. You can install it here: https://www.python.org/downloads/. After the installation you can run the programs by navigating in the terminal (Mac) or cmd (Windows) to the folder of the programs and type „python NAMEOFTHEPROGRAM.py“ or „py NAMEOFTHEPROGRAM.py“. „.py“ stands for python-files.
	1	Healthcheck (checkZettelkasten.py): it operates read only on the files in the zettelkasten. It checks, if your zettelkasten is konsistent. The criteria are: 1. are all IDs in the correct format and unique? 2. do all links point to an existing ID? 3. Do all links have the correct format? (Bild)
	2	buildIDs.py: it automatically assings a correct small letter to an zettel ID.
	4	overview.py: this program servesProgramm-Features: Solange ich mit der linken Maustaste auf einem Zettel gedrückt bleibe, wird der Zettel vergrößert angezeigt. Bei rechtem Mausklick auf einen Zettel baut er die Ansicht erneut um diesen Zettel auf. In das Feld kann ich eine ID eingeben. Enter. Ist die ID vorhanden, so baut sich um den Zettel mit dieser ID der Zettelkontext auf.
Unteres Menü - Einstellmöglichkeiten Linke Zettelpfad-Tiefe Breite der Zettelminiaturen Rechte Zettelpfad-Tiefe
Thematischen Zettelzugang und Zugang über die Gedanken-Quellen finde ich über die normale Ordnersuche im Explorer.
See testset, wo Testdaten so prepariert sind, sodass man die Wirkung der Programme erkennen kann.

Screenshots of files in the folder with preview. Screenshots of program with zettelnames without letter and afterwards with letter. Screenshots of health check zettelkasten.

## Limits of the Zettelkasten
If you have to deliver a concrete project with a deadline (e.g. thesis, dissertation, book) then it is maybe better to fill a file directly with your thoughts.

## Source of inspiration
The Zettelkasten is inspired by the Zettelkasten of Niklas Luhmann:
- Einblicke in das System der Zettel - Geheimnis um Niklas Luhmanns Zettelkasten: https://www.youtube.com/watch?v=4veq2i3teVk
- Johannes Schmidt: Der Zettelkasten als Zweitgedächtnis Niklas Luhmanns, 30. April 2016, Kunstverein Hannover: https://vimeo.com/173128404
- Zeitungsartikel in der Welt (2015): https://www.welt.de/regionales/nrw/article143147819/Ein-Zettelkasten-war-Luhmanns-zweites-Gehirn.html
- Niklas Luhmanns erklärt seinen Zettelkasten: https://www.youtube.com/watch?v=mCFP5i_0ibE