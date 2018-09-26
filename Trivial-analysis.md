Trivial analysis is where a single revealed tile can immediately provide information about the adjacent tiles.  

In this case the '2' is already satisfied and so any additional un-revealed tiles can be immediately cleared.

![](https://github.com/DavidNHill/Minesweeper/blob/master/Images/ReadMe/Trivial_analysis2.jpg)

In general, if a tile is satisfied then all other adjacent tiles can be safely cleared.


In this case the '1' is lacking a mine but there is only one place for the mine to go

![](https://github.com/DavidNHill/Minesweeper/blob/master/Images/ReadMe/Trivial_analysis1.JPG)

In general, if a tile is lacking _n_ mines and there are only _n_ adjacent un-revealed tiles then they must all be mines.