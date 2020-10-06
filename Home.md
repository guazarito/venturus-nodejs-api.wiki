API Routes:

**/github/searchrepos/:q**
   - Responsible for searching the repositories on github.
   - It also stores the history of searchs in a sqlite database
   - Returns the repository with the highest number of matches

**/getissues/:owner/:repos**
   - Responsible for getting the lastest 100 issues of the repository searched. 
   - Calculates the avg age and std ages from the the lastest 100 issues of the repository searched
   - Returns an object {nameRepo, number of issues, avg age, std age}
   (Future improvement: loop through all pages in order to get all issues from the searched repos)

**/getSearchs**
   - Responsible for getting all the history of searches stored in the db


Front-end:
![](http://br928.teste.website/~banda081/front/front.png)

