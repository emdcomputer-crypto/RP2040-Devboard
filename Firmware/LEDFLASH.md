//firmware to test our built in led in gpio17

const uint8_t LED_PIN = 17;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH); 
  delay(500);                  
  digitalWrite(LED_PIN, LOW);  
  delay(500);                  
}
