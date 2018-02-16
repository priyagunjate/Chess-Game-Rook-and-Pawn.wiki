Welcome to the Chess-Game-Rook-and-Pawn wiki!
# Problem Statement: 
Write a python program to do the following: Given the location of a ``rook(x1, y1)` on a chess board and location of a pawn (x2,y2)`. Find the minimum number of moves it will take for the rook to kill the pawn. Please bear in mind that 1. it is an 8x8 board 2. There are no other pieces on the board.
# Solution:
## Assumption:
 *  It is an 8x8 board 
*   There are no other pieces on the board.
*   Rook is killing  pawn
## Required Output:
Calculate rook  minimum number of moves ,for the rook to kill pawn.

While `(Rook = white) and (pawn=black) or vice versa` , rook can kill the pawn. Here, color
Of pieces is not mandatory ,we are assuming rook has to kill pawn at any condition. Now if pawn is going to move first, then pawn can directly kill Rook  but this not valid case in our assumption. So we took rook for the first move . 
**Case 1:**
Rook’s current position on board is (x1,y1). And Pawn’s current position on board is(x2,y2)
`
_Path 1 :_
_1.	_R(x1,y1) --> R(x2,y1) {first move}__
__2.	P(x2,y2) {can’t move}__
__3.	R(x2,y1) -->(R(x2,y2) & kill Pawn) {Total=2 moves}__

_  Path 2 :_
_1.	R(x1,y1)-->R(x1,y2) {first move}_
_2.	P(x2,y2) -->P(x2,y1) {pawn’s first move}_
_3.	R(x1,y2)-->R(x2,y2) {second move}_
_4.	P(x2,y1)-->P(x2,y0) {pawn’s second move}_
_5.	R(x2,y2)-->(R(x2,y0) & kill pawn) {**Total=3 moves**}_
`
# Output :
```. . . . . . . . 0 
. R . . . . . . 1 
. . P . . . . . 2 
. . . . . . . . 3 
. . . . . . . . 4 
. . . . . . . . 5 
. . . . . . . . 6 
. . . . . . . . 7 
0 1 2 3 4 5 6 7 8 
give path1 = 1 and path2 = 2```

now mention path name. we give invalid path name 
```3 
path1 ::- minimum numbers of moves for Rook to kill Pawn = 2 .```
Now run the program again for path = 1
```1
First move of Rook and Pawn cant move
. . . . . . . . 0 
. . . . . . . . 1 
. R P . . . . . 2 
. . . . . . . . 3 
. . . . . . . . 4 
. . . . . . . . 5 
. . . . . . . . 6 
. . . . . . . . 7 
0 1 2 3 4 5 6 7 8 
second move . "Rook killed Pawn"
. . . . . . . . 0 
. . . . . . . . 1 
. . R . . . . . 2 
. . . . . . . . 3 
. . . . . . . . 4 
. . . . . . . . 5 
. . . . . . . . 6 
. . . . . . . . 7 
0 1 2 3 4 5 6 7 8 
Numbers of moves for Rook in case of path1 = 2

path1 ::- minimum numbers of moves for Rook to kill Pawn = 2 .```
Again run the program for path = 2
```give path1 = 1 and path2 = 2
2
Rook second move
. . . . . . . . 0 
. R . . . . . . 1 
. P R . . . . . 2 
. . . . . . . . 3 
. . . . . . . . 4 
. . . . . . . . 5 
. . . . . . . . 6 
. . . . . . . . 7 
0 1 2 3 4 5 6 7 8 
Pawn second move
. . . . . . . . 0 
. R . . . . . . 1 
. P R . . . . . 2 
. . . . . . . . 3 
. . . . . . . . 4 
. . . . . . . . 5 
. . . . . . . . 6 
. . . . . . . . 7 
0 1 2 3 4 5 6 7 8 
Rook kill pawn at third move
. . . . . . . . 0 
. R . . . . . . 1 
R . . . . . . . 2 
. . . . . . . . 3 
. . . . . . . . 4 
. . . . . . . . 5 
. . . . . . . . 6 
. . . . . . . . 7 
0 1 2 3 4 5 6 7 8 
Numbers of moves for Rook in case of path2 = 3

path1 ::- minimum numbers of moves for Rook to kill Pawn = 2 .'''