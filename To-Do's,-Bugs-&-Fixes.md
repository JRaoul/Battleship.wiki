//find the source in _LastHit

			foreach (Target t in _LastHit) {

				if ((!foundOriginal && t.ShotAt == source) || (foundOriginal & t.Source == source)) {

					current = t;

					_LastHit.Remove(t);

					break; // TODO: might not be correct. Was : Exit For


# To Do

List of comments in the code indicating a 'to do' 

_UtilityFunctions.vb_


'SwinGame.FillRectangle(Color.Blue, left, top, width, height) - line 101

'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP - line 121

_MenuController.vb_

'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50) - line 117

'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50) - line 127

'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50) - line 140

'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT) - line 173

_DeploymentController.vb_
'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP) - line 118

'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP) - line 119

'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP) - line 122

'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP) - line 123

'    SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) - line 133

'Else - line 134

'    SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) - line 135

'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT) - line 138
                
'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT) - line 139

'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT) - line 146

'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP) - line 147