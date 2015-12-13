## main

## update
## gameOver
## window
## initializeBoard
## drawPiece
## paint
## resetPlay
## swapPlayer
## makeMove
## makeKing
## removePiece
## getAvailablePlays
## getUp
## getDown
## checkTeamPiece
## canJump
## getJumpCol
## getJumpRow	
	public int getJumpRow(int row, int col, int row2, int col2){
		int toRow = 0;
		if(col > col2 && row > row2 && gameData[row-2][col-2] == 0){
			toRow = row-2;
		}
		if(col > col2 && row < row2 && gameData[row+2][col-2] == 0){
			toRow = row+2;
		}
		if(col < col2 && row > row2 && gameData[row-2][col+2] == 0){
			toRow = row-2;
		}
		if(col < col2 && row < row2 && gameData[row+2][col+2] == 0){
			toRow = row+2;
		}
		return toRow;
	}