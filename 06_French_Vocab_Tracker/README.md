French Vocab Tracker

A self-directed language learning tool built to support daily French reading practice — currently tracking vocabulary from Le Petit Prince, chapter by chapter.

Live demo: https://yousrafattal.github.io/engineering-portfolio/06_French_Vocab_Tracker/vocab_tracker_standalone.html

Overview

Built this with the help of Claude after meeting a Tunisian lady and realizing wait... those 11 years of learning grammaire and conjugaison at school did not go to waste. I could understand the context, but when I came to express myself I just lacked vocabulary and so this was made to LEARN MORE VOCAB! (While reading fun books like The Little Prince :) )
So, this is a tailored tracker for any specific text I am reading, hopefully Finnish versions will be up soon (mutta Suomeksi on niin vaikeaa :c )

Features

- Persistent local storage — vocabulary and quiz progress save automatically in the browser via localStorage, no backend or account needed
- Weighted spaced repetition — flashcard quiz rounds prioritize words with lower accuracy, so weak vocabulary resurfaces more often than words already mastered
- Chapter-organized vocabulary — words are tagged by chapter as I progress through the book, keeping the list structured rather than a flat pile
- Export/import — vocabulary and progress can be exported to JSON and re-imported, allowing manual sync across devices (laptop, iPad) without a server
- Manual word entry — add new words directly through the interface as I encounter them

Tech stack

- Vanilla HTML, CSS, JavaScript — no frameworks or dependencies
- localStorage Web API for persistence
- Hosted via GitHub Pages
