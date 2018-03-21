# Top Down View GUI Plan
This document outlines the general plan for the Top Down GUI.
## Overview 
The Top Down GUI will be implemented in Java swing. It will work on the principle of having Panels inside panels to create a modular view. This decision allows for other functionality to be implemented later if desired and it prevents the view from being a massive single class that is overarching and hard to read.
## Panel Types
### General
In general, for all the panels, it will most likely be the case that each type of square on the board will need four separate files to accommodate all the orientations that are possible. Unless someone knows of a way to rotate a JPanel
### PropertyPanel
The property panel will be a square on the board that contains all of the visual elements that are on a property square including the name of the property, the cost of purchase and a section for the grouping color and the number of houses and hotels that are currently on that property. 

_Not Done_
