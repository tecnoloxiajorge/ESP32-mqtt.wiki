# Pantalla lcd
```java
unsigned long ultimoCambioPantalla = 0;
const unsigned long intervaloCambioPantalla = 10000;

void mostrarPantallaTemporizada() {
  if (millis() - ultimoCambioPantalla >= intervaloCambioPantalla) {
    ultimoCambioPantalla = millis();
    mostrarPantalla();
  }
}
void mostrarPantalla() {
  mylcd.clear();
  
  switch (pantallaActual) {
    case 0:
      mylcd.clear();
      mylcd.setCursor(0, 0);
      mylcd.print("T = ");
      mylcd.print(temperatura);
      mylcd.print(" C");

      mylcd.setCursor(0, 1);
      mylcd.print("H = ");
      mylcd.print(humedad);
      mylcd.print(" %");
      break;

    case 1:
      mylcd.clear();
      mylcd.setCursor(0, 0);
      mylcd.print("Dist: ");
      mylcd.print(distancia);
      mylcd.print(" cm");

      mylcd.setCursor(0, 1);
      mylcd.print("Luz: ");
      mylcd.print(porcentaje);
      mylcd.print(" %");
      break;

    case 2:
      mylcd.clear();
      mylcd.setCursor(0, 0);
      mylcd.print(mensajeFecha.substring(0, 16)); // Línea 1: Fecha
      mylcd.setCursor(0, 1);
      mylcd.print(mensajeTexto.substring(0, 16)); // Línea 2: Texto
      break;
  }

      pantallaActual = (pantallaActual + 1) % 3; // Rota entre 0,1,2
}