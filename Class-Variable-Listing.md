	private static final long serialVersionUID = 1L;
	public static int width = 512, height = width; //square parameters for now
	public static final int EMPTY = 0, RED = 1, RED_KING = 2, WHITE = 3, WHITE_KING = 4;
	public static final int tileSize = width/8;
	public static final int numTilesPerRow = width/tileSize;
	public static int[][] gameData = new int[numTilesPerRow][numTilesPerRow];
	public static int[][] baseGameData = new int[numTilesPerRow][numTilesPerRow];
	
	public boolean gameInProgress = true;
	public int currentPlayer = RED;
	public boolean inPlay = false;
	public static int[][] availablePlays = new int[numTilesPerRow][numTilesPerRow];
	public int storedRow, storedCol;
	public boolean isJump = false;