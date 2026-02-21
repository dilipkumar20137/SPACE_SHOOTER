# SPACE_SHOOTER
ESP32-based Space Shooter (Arcade Game) developed with 128x64 OLED display, joystick module, and push buttons. Includes real-time player control functionality, bullet shooting, enemy movement, collision detection, and scoring. Validates the concept of embedded programming and ADC handling.

-------Code of our project---------

#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// OLED-SETUP:-----------
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

// PIN-DEFINITIONS:--------
#define JOY_X 34    //VRx for move to ADC1
#define JOY_Y 35    //VRy for move to ADC1
#define JOY_SW 25   // Joystick fire button
#define RST_BIN 23  // Restart button

// GAME VARIABLES:-------
int playerX;
int bulletX, bulletY;
bool bulletActive = false;
int enemyX, enemyY;
int score = 0;
bool gameOver = false;

// DEADZONE FOR JOYSTICK:-------
const int DEADZONE = 500;

void setup() {
 pinMode(JOY_SW, INPUT_PULLUP);
 pinMode(RST_BTN, INPUT_PULLUP);

 if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
   for (;;); // DON'T CONTINUE IF OLED NOT FOUND
 }

 showTitleScreen();
 startGame();
}

void loop() {
  if (gameOver) {
    display.clearDisplay();
    display.setTextSize(2);
    display.setCursor(20, 20);
    display.println("GAME OVER");
    display.setTextSize(1);
    dispaly.setCursor(20, 50);
    display.print("Score: "):
    dispaly.print(score);
    display.dispaly();

    // WAIT FOR REDTART BUTTON PRESS:--------
    if (digitalRead(RST_BTN) == LOW) {
      delay(300); // debounce
      while (digitalRead(RST_BTN) == LOW); // wait for release
      startGame();
    }
    return;
  }

  //READ JOYSTICK:-------
  int xVal = analogRead(JOY_X);

  if (xVal < 2048 - DEADZONE)) playerX -=2;  // Move left 
  if (xVal > 2048 + DEADZONE)) playerX += 2;  // Move right

  if (playerX < 0) playerX = 0;
  if (playerX > SCREEN_WIDTH - 10) playerX = SCREEN_WIDTH - 10;

  // FIRE BULLET:----------
  if (digitalRead(JOY_SW) == LOW && !bulletActive) {
    bulletActive = true;
    bulletX = playerX + 5;
    bulletY = SCREEN_HEIGHT - 12;
  }

  // MOVE BULLET:----------
  if (bulletActive) {
    bulletY -= 3;
    if (bulletY < 0) bulletActive = false;
  }

  // MOVE ENEMY:---------
  enemyY += 1;
  if (enemyY > SCREEN_HEIGHT - 8) {
    gameOver = true; // Enemy reached bottom
  }

  // COLLISION CHECK:-----------
  if (bulletActive && bulletX >= enemyX && bulletX <= enemyX + 8 &&
      bulletY >= enemyY && bulletY <= enemyY + 8) {
    score++;
    bulletActive = false;
    enemyX = random(0, SCREEN_WIDTH - 8);
    enemyY = 0;
  }

  // DRAW EVERYTHING:-----------
  display.clearDisplay();

  // Draw player spacecraft
  display.fillTriangle(playerX, SCREEN_HEIGHT - 5, playerX + 10, SCREEN_HEIGHT - 5,
                       playerX + 5, SCREEN_HEIGHT - 15, SSD1306_WHITE);

  // DRAW BULLET:-----------
  if (bulletActive) {
    display.drawLine(bulletX, bulletY, bulletX, bulletY - 3, SSD1306_WHITE);
  }

  // DRAW ENEMY:-----------
  display.fillRect(enemyX, enemyY, 8, 8, SSD1306_WHITE);

  // DRAW SCORE:-----------
  display.setTextSize(1);
  display.setCursor(0, 0);
  display.print("Score: ");
  display.print(score);

  display.display();
  delay(40);
}

void showTitleScreen() {
  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(10, 20);
  display.println("SPACE SHOOTER");
  display.display();
  delay(2000);
}

void startGame() {
  playerX = SCREEN_WIDTH / 2 - 5;
  bulletActive = false;
  score = 0;
  enemyX = random(0, SCREEN_WIDTH - 8);
  enemyY = 0;
  gameOver = false;
}
