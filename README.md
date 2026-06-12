


# Coding


#include <OneWire.h>
#include <DallasTemperature.h>
#include <HardwareSerial.h>

#define FLAME_PIN 34
#define TEMP_PIN 4
#define BUZZER 25

OneWire oneWire(TEMP_PIN);
DallasTemperature sensors(&oneWire);

HardwareSerial gsmSerial(2);  // UART2 for SIM800L

void setup() {
  Serial.begin(115200);

  pinMode(FLAME_PIN, INPUT);
  pinMode(BUZZER, OUTPUT);

  sensors.begin();

  // GSM setup
  gsmSerial.begin(9600, SERIAL_8N1, 26, 27);

  delay(3000);
  sendSMS("System Started: Fire Alert System Running.");
}

void loop() {
  // Read temperature
  sensors.requestTemperatures();
  float temperature = sensors.getTempCByIndex(0);

  // Read flame sensor
  int flameDetected = digitalRead(FLAME_PIN); // LOW means FLAME detected

  if (flameDetected == LOW || temperature > 60) {

    digitalWrite(BUZZER, HIGH);

    String message = "FIRE ALERT!\n";
    message += "Temperature: " + String(temperature) + " C\n";
    message += "Flame Detected!";

    sendSMS(message);

    delay(10000);  // Avoid sending too many messages
  } 
  else {
    digitalWrite(BUZZER, LOW);
  }

  delay(500);
}

void sendSMS(String msg) {
  gsmSerial.println("AT+CMGF=1");  
  delay(500);
  gsmSerial.println("AT+CMGS=\"+919865645021\""); // Replace with your phone number
  delay(500);
  gsmSerial.println(msg);
  gsmSerial.write(26);  // CTRL+Z to send SMS
  delay(3000);
}




# prototype


<img width="353" height="448" alt="image" src="https://github.com/user-attachments/assets/5d452c83-fdba-40a5-8618-dca0c18a93a3" />








<img width="391" height="448" alt="image" src="https://github.com/user-attachments/assets/a46172cc-a42a-4d8b-8995-4e69b6ed229a" />









# Output




<img width="270" height="442" alt="image" src="https://github.com/user-attachments/assets/8665e906-096c-413f-b34f-fa33aff317e4" />









