# List of functions missing summary comments

_AllPlayer.vb_

Public Sub New(ByVal game As BattleShipsGame)

_Player.vb_

Public Overridable Sub RandomizeDeployment() - line 201

Public ReadOnly Property Score() As Integer - line 134

Public ReadOnly Property Hits() As Integer - line 117

Public ReadOnly Property IsDestroyed() As Boolean - line 84

Public Sub New(ByVal controller As BattleShipsGame) - line 41

_Ship.vb_

Public Sub New(ByVal ship As ShipName) - line 79

Public ReadOnly Property Direction() As Direction - line 73

Public ReadOnly Property Column() As Integer - line 67

_AlMediumPlayer.vb_

Public Sub New(ByVal controller As BattleShipsGame) - line 20

Friend Sub New(ByVal shootat As Location, ByVal source As Location) - line 40

Public Sub New(ByVal game As BattleShipsGame) - line 93

_GameController.vb_

Private Sub PlayMissSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean) - line 122

Private Sub PlayHitSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean) - line 112

_GameResources.vb_

Private Sub LoadFonts() - line 6

Private Sub LoadImages() - line 13

Private Sub LoadSounds() - line 39

Private Sub LoadMusic() - line 49

Public Function GameFont(ByVal font As String) As Font - line 59

Private Sub ShowLoadingScreen() - line 142

Private Sub PlaySwinGameIntro() - line 158

Private Sub ShowMessage(ByVal message As String, ByVal number As Integer) - line 177

Private Sub EndLoadingScreen(ByVal width As Integer, ByVal height As Integer) - line 192

Private Sub NewFont(ByVal fontName As String, ByVal filename As String, ByVal size As Integer) - 206

Private Sub NewImage(ByVal imageName As String, ByVal filename As String) - 210

Private Sub NewTransparentColorImage(ByVal imageName As String, ByVal fileName As String, ByVal transColor As Color) - 214

Private Sub NewTransparentColourImage(ByVal imageName As String, ByVal fileName As String, ByVal transColor As Color) - 218

Private Sub NewSound(ByVal soundName As String, ByVal filename As String) - 222

Private Sub NewMusic(ByVal musicName As String, ByVal filename As String) - 226

Private Sub FreeFonts() - 230

Private Sub FreeImages() - 237

Private Sub FreeSounds() - 244

Private Sub FreeMusic() - 251

Public Sub FreeResources() - 258

_UtilityFunctions.vb_

Public Sub DrawAnimationSequence() - line 263

Public Sub DrawAnimations() - line 257

Public Sub UpdateAnimations() - line 242

Private Sub AddAnimation(ByVal row As Integer, ByVal col As Integer, ByVal image As String) - line 224

Public Sub AddSplash(ByVal row As Integer, ByVal col As Integer) - line 218

Public Sub AddExplosion(ByVal row As Integer, ByVal col As Integer) - line 214