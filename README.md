# Spotify Display
<img width="748" height="684" alt="image" src="https://github.com/user-attachments/assets/643c8097-7cb3-4eb7-9775-aa01b97062ef" />

This is a display that will show the current track that is playing on Spotify. Using the three tactile switches to receive input, you can go to the previous song, the next song or pause it.

I made this project for Hack Club Stasis. It is the first project I have ever made and was featured as a starter project on Stasis. I chose this project, as it would be a constant reminder of my efforts as it sat at my desk, and interacted with it.

<img width="1810" height="1810" alt="image" src="https://github.com/user-attachments/assets/fa8e8e63-e166-4f8c-8666-00cbfcc1c811" />


The front of the Spotify Display

<img width="1084" height="1072" alt="image" src="https://github.com/user-attachments/assets/6cb89107-ac74-46c5-b424-bf9d301eff07" />

The top of the Spotify Display

<img width="1084" height="1072" alt="image" src="https://github.com/user-attachments/assets/2e246237-759d-4566-8881-46bbde4cfb83" />
<img width="1018" height="1056" alt="image" src="https://github.com/user-attachments/assets/257917d9-4d68-423e-8d73-d0cb9b7c0d33" />

The back of the Spotify Display with and without the cover.

<img width="1234" height="984" alt="image" src="https://github.com/user-attachments/assets/b4886538-4619-4cb5-b296-512d16de598d" />

The cover of the Spotify Display.

<img width="1730" height="1280" alt="image" src="https://github.com/user-attachments/assets/d52fb659-216b-4384-93f2-974cd1139a37" />

The wiring diagram. 

## Firmware Setup

1. **Prepare the sketch folder.** The Arduino IDE requires the sketch to sit in a folder with the same name as the `.ino` file. Copy `Firmware/spotify_display.ino` into a new folder named `spotify_display/` (or rename the `Firmware` folder to `spotify_display`) before opening it.

2. **Install the libraries.** The sketch includes `ArduinoJson`, `Adafruit_GFX`, `Adafruit_ST7735`, and `SpotifyEsp32`:
   - `Libraries/` bundles the Adafruit GFX, Adafruit ST7735, and SpotifyEsp32 (v3.0.0) zips. Install them with Sketch → Include Library → Add .ZIP Library..., or unzip them into your Arduino `libraries/` folder.
   - Install ArduinoJson, Adafruit BusIO, and Adafruit seesaw Library from the Library Manager; these dependencies are not bundled.
   - `WiFi`, `WiFiClientSecure`, `SPI`, and `SD` ship with the ESP32 Arduino core. Install the `esp32` board package (by Espressif) in the Boards Manager and select your ESP32 model under Tools → Board.

3. **Create a Spotify app.** In the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/applications), create an app, enable the Web API, add the redirect URI `https://spotifyesp32.vercel.app/api/spotify/callback`, and copy your Client ID and Client Secret.

4. **Get a refresh token.** Follow the flow in the bundled SpotifyEsp32 README (see its `loginExample` sketch or its v3 video tutorial): run the login example once with your WiFi and app credentials, complete the login URL shown in the Serial Monitor, and copy the refresh token it prints. The display sketch uses the three-argument constructor, `Spotify sp(CLIENT_ID, CLIENT_SECRET, REFRESH_TOKEN)`, so it re-authenticates automatically on boot instead of repeating the browser login.

5. **Fill in your credentials locally.** Near the top of `spotify_display.ino`, set the `SSID`, `PASSWORD`, `CLIENT_ID`, `CLIENT_SECRET`, and `REFRESH_TOKEN` constants without committing their values, then upload the sketch to the ESP32 with the Serial Monitor open at 115200 baud. Because SpotifyEsp32 uses HTTPS, if the sketch does not fit in flash, select a larger partition scheme under Tools (the library README suggests increasing the application partition above the default 1.2 MB).

| Name                      | Purpose                                                                                               | Quantity | Total Cost (USD) | Link | Distributor |
|---------------------------|-------------------------------------------------------------------------------------------------------|----------|------------------|------|-------------|
| Breadboard                | To test if the components all do their assigned function before putting them in the case.            | 1        | 1.63             | https://www.aliexpress.com/item/1005007113555303.html | AliExpress |
| Keycaps                   | To allow the project to have a more aesthetic look and protect wear and tear of the tactile switches.| 1        | 2.78             | https://www.aliexpress.com/item/1005005825113345.html | AliExpress |
| Dupont Cables             | To connect the LCD screen and the ESP32 to display the code.                                          | 1        | 0.65             | https://www.aliexpress.com/item/32550428904.html      | AliExpress |
| LCD Screen                | To display the code of the program such as show the current song.                                     | 1        | 1.76             | https://www.aliexpress.com/item/1005009694393491.html | AliExpress |
| ESP32 Board               | To run the code of the project.                                                                       | 1        | 6.01             | https://www.aliexpress.com/item/1005004740051202.html | AliExpress |
| Tactile Keyboard Switches | They allow you to interact with the display.                                                          | 1        | 2.76             | https://www.aliexpress.com/item/1005005947302385.html | AliExpress |

The Bill of Materials.
