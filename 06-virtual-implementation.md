# 6.1 2D SKETCHES OF ALL PARTS

## TOP-DOWN SCHEMATIC DIAGRAM
<img width="727" height="801" alt="WhatsApp Image 2026-06-07 at 8 28 32 PM" src="https://github.com/user-attachments/assets/1d09b52d-6c9c-4f70-8ebc-efb3f3692899" />

## MAIN BODY
<img width="985" height="583" alt="image" src="https://github.com/user-attachments/assets/3d54110e-5d6c-4c4e-bdbf-7d2af7f96a0e" />

## LINKS
<img width="268" height="374" alt="image" src="https://github.com/user-attachments/assets/9e911c93-2403-47b9-b864-6ad721f1f7e4" />


## BASE
<img width="258" height="342" alt="image" src="https://github.com/user-attachments/assets/e09b6dfa-a501-4a4b-a149-00a115f4a988" />

## ROD
<img width="677" height="181" alt="image" src="https://github.com/user-attachments/assets/fb8e55ad-97a6-4139-8b6a-1822c64add63" />


## FOOT
<img width="486" height="373" alt="image" src="https://github.com/user-attachments/assets/2b23bb1f-1c81-432d-824c-75c221d7facb" />


## LINKS
<img width="351" height="140" alt="image" src="https://github.com/user-attachments/assets/7810e65d-513d-46e8-b35e-b0358343efc5" />


## GEARS
<img width="750" height="475" alt="image" src="https://github.com/user-attachments/assets/4c02082a-537d-481b-bdeb-66200fba862f" />


# 6.2 3D MODELLING IN ONSHAPE

## GEAR FOR ROTATING HINGES
<img width="1778" height="945" alt="image" src="https://github.com/user-attachments/assets/c47918f0-382f-4a39-ab11-70e2902ba7ac" />


## GEARS ATTACHED TO SHAFT OF SERVO MOTOR THEN THE ROD
<img width="1651" height="953" alt="image" src="https://github.com/user-attachments/assets/fd7f923d-d599-450d-960b-3b9a405be6d5" />


## LINKAGES TO HOLD THE FOOT HINGES
<img width="1776" height="946" alt="image" src="https://github.com/user-attachments/assets/4f7e2656-8552-466b-a311-03ac5756933c" />


## FOOT LINKAGES, KLAANE MECHANISM-CRANK AND ROCKER
<img width="1283" height="868" alt="image" src="https://github.com/user-attachments/assets/851d6991-8810-4515-950b-9a47f6a301a7" />


## BODY OF THE SPIDER 
<img width="730" height="470" alt="image" src="https://github.com/user-attachments/assets/92bf5be3-b5fa-444a-9907-b44dcb52dc02" />


## KLANN LINKAGE MECHANISM
<img width="680" height="406" alt="image" src="https://github.com/user-attachments/assets/5fdda799-4a45-45b7-a008-3c30b0b09cba" />


## ROD
<img width="972" height="567" alt="image" src="https://github.com/user-attachments/assets/11b84d26-5203-445d-94b1-e79c81ad93af" />


## TOP VEIW 
<img width="755" height="349" alt="image" src="https://github.com/user-attachments/assets/6bfb1bbb-db03-4c6a-b883-0f4259e95d01" />
  


# SIDE VEIW 
<img width="454" height="337" alt="image" src="https://github.com/user-attachments/assets/e534d2e6-b8c7-4229-b76d-02fcc9f59fc8" />



## BOTTOM VIEW
<img width="750" height="337" alt="image" src="https://github.com/user-attachments/assets/fba5ce4c-21af-4077-808d-b773ea0a3595" />



## FINAL ASSEMBLY OF PROTOTYPE
<img width="938" height="469" alt="image" src="https://github.com/user-attachments/assets/3de96fe6-ae37-4d36-a0b0-0630290dc83e" />


# 6.3 CIRCUIT DIAGRAM 
<img width="1600" height="864" alt="WhatsApp Image 2026-06-07 at 11 27 52 PM" src="https://github.com/user-attachments/assets/11725ad9-a2e9-492c-a16d-e493ef196cf3" />




## CODE TO RUN THE CIRCUIT
<img width="1059" height="530" alt="image" src="https://github.com/user-attachments/assets/22b9e6c5-0f29-4e17-bddd-f092ae39f8b3" />

#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <DHT.h>
#include <Adafruit_BMP280.h>
#include <ESP32Servo.h>
#include <ArduinoJson.h>

// ---------------------------------------------------------
// Pin Definitions
// ---------------------------------------------------------
#define DHTPIN 19
#define DHTTYPE DHT11

#define BMP_SDA 21
#define BMP_SCL 22

#define TRIG_PIN 5
#define ECHO_PIN 18

#define SERVO_PIN 23

// ---------------------------------------------------------
// Global Objects & Constants
// ---------------------------------------------------------
DHT dht(DHTPIN, DHTTYPE);
Adafruit_BMP280 bmp; // I2C
Servo myServo;

AsyncWebServer server(80);
AsyncWebSocket ws("/telemetry");

// CHANGE THESE to match your mobile hotspot details exactly
const char* ssid = "A06";         
const char* password = "12344321"; 

unsigned long lastTelemetryTime = 0;
bool isMovingForward = false;
float currentDistanceCm = 100.0; // Track globally for collision checks

// Helper to read Ultrasonic Sensor (HC-SR04)
float getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  long duration = pulseIn(ECHO_PIN, HIGH, 10000); // 10ms timeout
  if (duration == 0) return -1.0;
  return duration * 0.034 / 2.0; // Distance in cm
}

void setup() {
  Serial.begin(115200);
  Serial.println("Initializing Spider Boat Controller...");

  // 1. Initialize Servo
  myServo.attach(SERVO_PIN);
  myServo.write(90); // Center position (Stop state)

  // 2. Initialize HC-SR04 Ultrasonic Pins
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // 3. Initialize Sensors
  dht.begin();
  if (!bmp.begin(0x76)) {
    Serial.println("Could not find a valid BMP280 sensor, checking connections...");
  }

  // 4. Connect to Mobile Hotspot
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.print("Connecting to Mobile Hotspot");
  
  // Wait for connection (runs indefinitely until connected)
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  Serial.println("");
  Serial.println("\n--- WiFi Connected ---");
  Serial.print("Connected to Hotspot: ");
  Serial.println(ssid);
  Serial.print("ESP32 IP Address: ");
  Serial.println(WiFi.localIP()); // COPY THIS IP ADDRESS
  Serial.println("----------------------\n");

  // 5. Setup Web Server (Enable CORS for Chrome UI connection)
  DefaultHeaders::Instance().addHeader("Access-Control-Allow-Origin", "*");

  // --- HTTP Command Endpoints ---
  server.on("/forward", HTTP_GET, [](AsyncWebServerRequest *request){
    // Obstacle check: Do not move forward if something is closer than 20cm
    if (currentDistanceCm > 0 && currentDistanceCm < 20.0) {
      myServo.write(90); // Stop
      isMovingForward = false;
      Serial.println("[API] Forward command blocked: Obstacle detected!");
    } else {
      myServo.write(0); // 0 is forward speed on 360-degree servo
      isMovingForward = true;
    }
    request->send(200, "text/plain", "OK");
  });

  server.on("/backward", HTTP_GET, [](AsyncWebServerRequest *request){
    myServo.write(180); // 180 is backward speed on 360-degree servo
    isMovingForward = false; 
    request->send(200, "text/plain", "OK");
  });

  server.on("/stop", HTTP_GET, [](AsyncWebServerRequest *request){
    myServo.write(90); // 90 stops continuous rotation servo
    isMovingForward = false;
    request->send(200, "text/plain", "OK");
  });

  server.on("/left", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain", "OK");
  });
  
  server.on("/right", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain", "OK");
  });

  // 6. Bind WebSocket Telemetry Route
  server.addHandler(&ws);

  // 7. Start Web Server
  server.begin();
  Serial.println("HTTP Web Server running.");
}

void loop() {
  ws.cleanupClients();

  // Read Ultrasonic distance
  currentDistanceCm = getDistance();

  // Automatic Collision Avoidance Check (20 cm safety boundary)
  if (isMovingForward && currentDistanceCm > 0.0 && currentDistanceCm < 20.0) {
    myServo.write(90); // Force stop
    isMovingForward = false;
    Serial.println("[AUTO-STOP] Obstacle detected! Stopped bot.");
  }

  // Send Telemetry at 10Hz (every 100 milliseconds)
  if (millis() - lastTelemetryTime > 100) {
    lastTelemetryTime = millis();
    
    // Read Temperature & Pressure
    float altitude = bmp.readAltitude(1013.25);
    float temperature = dht.readTemperature();
    float humidity = dht.readHumidity();
    float pressure = bmp.readPressure() / 100.0F; // Pa to hPa
    
    // Format JSON document to send over WebSocket
    JsonDocument doc;
    
    if (currentDistanceCm > 0) {
      doc["distance"] = String(currentDistanceCm / 100.0, 2).toFloat(); // Convert cm to meters
    } else {
      doc["distance"] = 0;
    }
    
    doc["altitude"] = String(altitude, 1).toFloat();
    doc["temperature"] = isnan(temperature) ? 0.0F : String(temperature, 1).toFloat();
    doc["humidity"] = isnan(humidity) ? 0.0F : String(humidity, 1).toFloat();
    doc["pressure"] = isnan(pressure) ? 0.0F : String(pressure, 1).toFloat();
    doc["battery"] = 100; // Place holder battery metric
    doc["obstacle"] = (currentDistanceCm > 0.0 && currentDistanceCm < 20.0);
    
    char jsonString[250];
    serializeJson(doc, jsonString);
    ws.textAll(jsonString); // Broadcast telemetry to web UI client
  }
}


# 6.4 FLOW CHART-WORKING PROCESS
<img width="1054" height="1492" alt="WhatsApp Image 2026-04-27 at 11 22 24 PM" src="https://github.com/user-attachments/assets/a6be1635-af02-4a9d-880d-4a248f21f753" />


## BILL OF MATERIALS
<h2>Mechanical Components</h2>

<table>
<tr>
<th>Sl.No</th>
<th>Component</th>
<th>Specification</th>
<th>Quantity</th>
</tr>

<tr><td>1</td><td>Foam Sheet</td><td>10 mm thickness</td><td>1</td></tr>
<tr><td>2</td><td>Side Frame</td><td>Acrylic Sheet, 4 mm</td><td>4</td></tr>
<tr><td>3</td><td>Gear-1</td><td>Acrylic Sheet, 4 mm</td><td>6</td></tr>
<tr><td>4</td><td>Nylon Rod</td><td>Ø8 mm × 90 mm</td><td>1</td></tr>
<tr><td>5</td><td>Base Plate</td><td>Acrylic Sheet, 4 mm</td><td>1</td></tr>
<tr><td>6</td><td>Aluminium Rod</td><td>Ø8 mm × 100 mm</td><td>1</td></tr>
<tr><td>7</td><td>Coupling Spacers</td><td>Acrylic/Aluminium Spacer, 4 mm</td><td>22</td></tr>
<tr><td>8</td><td>Gear-2</td><td>Acrylic Sheet, 4 mm</td><td>1</td></tr>
<tr><td>9</td><td>Fevikwik Adhesive</td><td>Instant Adhesive</td><td>1</td></tr>
<tr><td>10</td><td>Leg Plates</td><td>Acrylic Sheet</td><td>8</td></tr>
<tr><td>11</td><td>Link Plates</td><td>Acrylic Sheet</td><td>8</td></tr>
<tr><td>12</td><td>Nut Bolt Set</td><td>M6</td><td>5</td></tr>
<tr><td>13</td><td>Bolt Sleeves</td><td>Ø4 mm × 10 mm</td><td>4</td></tr>
<tr><td>14</td><td>Nut Bolt Set</td><td>Ø4 mm × 25 mm</td><td>8</td></tr>
<tr><td>15</td><td>Nut Bolt Set</td><td>Ø4 mm × 15 mm</td><td>8</td></tr>
<tr><td>16</td><td>Sleeves</td><td>Ø4 mm × 25 mm</td><td>2</td></tr>
<tr><td>17</td><td>Fevikwik</td><td>Adhesive</td><td>1</td></tr>
<tr><td>18</td><td>Sleeves</td><td>Ø6 mm × 30 mm</td><td>1</td></tr>
<tr><td>19</td><td>Nylon Rod</td><td>Ø8 mm × 200 mm</td><td>1</td></tr>
<tr><td>20</td><td>Nut Bolt</td><td>Ø4 mm × 30 mm</td><td>1</td></tr>
<tr><td>21</td><td>Top Plate</td><td>Acrylic Sheet, 4 mm</td><td>1</td></tr>
<tr><td>22</td><td>Washers</td><td>Ø8 mm</td><td>12</td></tr>
<tr><td>23</td><td>acrylic sheet</td><td>Ø4 mm</td><td>4</td></tr>

</table>

<h2>Electronics Components</h2>

<table>
<tr>
<th>Sl.No</th>
<th>Component</th>
<th>Specification</th>
<th>Quantity</th>
</tr>

<tr><td>1</td><td>ESP32 Development Board</td><td>Dual-Core Wi-Fi + Bluetooth Microcontroller</td><td>1</td></tr>

<tr><td>2</td><td>MG995 Servo Motor</td><td>High Torque Servo Motor (4.8V–7.2V)</td><td>1</td></tr>

<tr><td>3</td><td>HC-SR04 Ultrasonic Sensor</td><td>Distance Measurement Sensor (2–400 cm)</td><td>1</td></tr>

<tr><td>4</td><td>DHT11 Sensor</td><td>Temperature & Humidity Sensor</td><td>1</td></tr>

<tr><td>5</td><td>BMP280/BMP388 Sensor</td><td>Pressure, Temperature & Altitude Sensor</td><td>1</td></tr>

<tr><td>6</td><td>Breadboard</td><td>Half Size Solderless Breadboard</td><td>1</td></tr>

<tr><td>7</td><td>Jumper Wires</td><td>Male-Male / Male-Female Assorted</td><td>20+</td></tr>

<tr><td>8</td><td>5V DC Adapter</td><td>5V, 2A Power Supply</td><td>1</td></tr>

<tr><td>9</td><td>USB Cable</td><td>Micro-USB Programming Cable</td><td>1</td></tr>

</table>