![construct](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS-heeLpyNdlnJNEYVd6dp7TQSh6ShDDhvp3VHlQkb0qxaHme-oXQ)

For beginners: see [starting with R](http://swcarpentry.github.io/r-novice-inflammation/)

#  Good practice: 
## code standard
- in english, consistent style
- object names: representative, as unique as possible (in R), intention revealing names (pronounceable and searchable) 
- function documentation: intended purpose, requirement input (float, int, strings, classes...) , output
- clear formatting and commenting
- error handling (use exceptions rather than return codes)

- break your code: no length, no repetitive code: blocks with functions
- avoid `for` loops: use `apply family`functions instead OR `iterators` (apply iterator to your functions) 

## Helper to clean your code:
(Lars: packrat)
`ctrl+a`: select all
`ctrl+shift+a`: cleaning

# Writing your packages
## Choosing the right Licence
(Karin)

## Creating your package
See [related wiki](https://github.com/NorwegianVeterinaryInstitute/organizational/wiki/Writing-a-package-in-R)

# Links:
[Best practices for writing code](http://swcarpentry.github.io/r-novice-inflammation/06-best-practices-R/index.html)

Some style guides: (Could be checked if makes sense for those using R - maybe adopting one?)

<http://r-pkgs.had.co.nz/style.html> : part of this [R package](http://r-pkgs.had.co.nz/) book

<http://adv-r.had.co.nz/Style.html>

<https://google.github.io/styleguide/Rguide.xml>

<https://style.tidyverse.org/>

## Going further:
A programmer reference book for writing code (but not specific to R): 

[clean code](https://books.google.no/books/about/Clean_Code.html?id=hjEFCAAAQBAJ&source=kp_book_description&redir_esc=y)

