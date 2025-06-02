# luminosidad (LDR en %)
```java
void luminosidad() {
  int lectura = analogRead(LDR_PIN); // Valor entre 0 y 4095 (ESP32)
  
  // Convertimos la lectura a porcentaje de luz (inverso si LDR baja con más luz)
  int porcentaje = map(lectura, 0, 4095, 100, 0); 

  // Publicamos el porcentaje de luminosidad
  client.publish(TOPIC_LDR, String(porcentaje).c_str(), true);
}
´´´