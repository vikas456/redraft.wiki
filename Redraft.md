# Tutorial over how to use Redraft!

## Introduction
The Redraft web application is a tool I developed to help users visualize how their fantasy picks stack up to the picks actual potential over the years in hope to give users a better understanding of how certain players have performed over their careers. There are many features within the application including the ability to resort any of the drafts over the past ten years to see how, if the draft were to happen today, what order players would have been drafted based on fantasy points. Additionally, a scatterplot is provided that changes upon the year selection which helps display in a more visual manner the differences between actual and newly projected picks.

## How to use the Application?

### App Explanation
This section explains in more detail the reasoning behind its creation.

### Formula
This section links you to the formula used to calculate fantasy points.

### Table and Player Selection
Here is the brunt of the application. The user should select a year which will render a table that displays player name, pick, and where they would fall if they were redrafted today. The table is also conveniently sorted based on redraft order in case you need to use it to make a split second fantasy decision on draft night. After selecting the year it may take a few seconds to fetch and render the data. 

Additionally, the user can select a player by clicking on their name. This will highlight the row pink and populate the text area to the right with information about the selected player including his name, position, and **current** team.

There is also a link to the player's wikipedia page if one exists, otherwise the page will return a 404 error.
Lastly, this section shows who the biggest steal and bust of the draft were based on the fantasy points they accumulated over their respective careers. Note this is not necessarily the best and worst players in the draft as this is a common incorrect conclusion to run into. This specific section was in hopes that later in the draft if the user needs a quick filler selection. Here is one that might have the potential to make an impact.

### Scatterplot
The data from the table section is extrapolated into a scatterplot. The user can move their mouse over a point which will render a div on the right side of the chart that will show the pick and redraft pick of the chosen dot. Note that the table is set to a fixed width and height and might cause issues on smaller screens, including mobile devices.

### Interesting Findings
Here is some interesting findings that I found for the drafts over the past ten years, nothing much else to say. 