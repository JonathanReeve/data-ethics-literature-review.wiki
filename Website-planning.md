The first web prototype should include, at minimum (June 9): 

 - Course explorer:
   + Universities are nodes - size correlates with # of courses given
   + Courses are nodes 
      - Clicking on a course node shows you assigned text nodes
        + Clicking on a text node takes you to the text explorer
   + Edges are courses given at those universities
  
 - Text explorer: 
   + Texts are nodes - size correlates with # courses that assign it
       - Clicking on a text shows courses that assign it
         + Clicking on a course node takes you to the course explorer
   + Edges are citations between them (directed; arrows)

The second web prototype should include (June 23):

- A geographic map of university locations

- Text analysis:
   + Functions as a recommendation engine based on similarity 
   + Topic modeling might also be useful.  
The proximity of two texts' nodes is based on their document similarity in terms of word embedding/semantic similarity.  

Future iterations should:
- A form that requests user-submitted date:  additional course and text information

Low priority or sticky issues include:
- How to or whether to link to information about people.  If we link to ORCID and state courses they taught, that might be safe.  To describe the provenance of the data in situations where it's sensitive or deal with people personally.  "This course data we gathered from this spreadsheet and this publication data we gathered from ORCID" 
