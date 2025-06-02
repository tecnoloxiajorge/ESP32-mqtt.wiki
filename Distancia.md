# distancia
```java
void procesarDistancia() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duration = pulseIn(ECHO_PIN, HIGH);
  
  float distancia = (duration / 2.0) / 28.5;

  if (distancia > 30.0) {
    barrera.write(0); // baja la barrera
  } else {
    barrera.write(180); // sube la barrera
    delay(500);         // espera para permitir la subida
  }

  client.publish(TOPIC_DISTANCIA, String(distancia).c_str(), true);
  //Serial.print("Distancia: ");
  //Serial.print(distancia);
  //Serial.println(" cm");
  delay(300);
}