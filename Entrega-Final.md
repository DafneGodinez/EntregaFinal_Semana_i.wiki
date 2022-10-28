
# Entrega Final Semana i 

# Manejo de archivos de audio en IoT con el ESP32 y Firebase

Integrantes:

- Moisés Miles Barajas A01730779

- Dafne Valeria Godínez Madrigal A01732907

## Objetivo:
Se debe entregar un sistema que mida tres variables físicas diferentes en el ESP32 (temperatura, presión, luz, etc). Los valores medidos son enviados a un broker y almacenados en una base de datos en Firebase. Se puede hacer una consulta de los datos enviados al broker o a la base de datos desde la computadora (Python) o desde el celular (AppInventor).

El equipo de trabajo deberá entregar un github con los programas usados y un reporte completo de las conexiones físicas y las funciones empleadas en sus códigos.

## Código 

Se deben definir las credenciales para poder conectarnos a internet así como el API Key de la base de datos que se va a usar y su URL para poder acceder a ella:
```C++
// Insert Firebase project API Key
#define API_KEY "AIzaSyCJp3wOiDbR_zhVGDhq88HtoQ6bXp8NqQg"

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "https://semana-i-esp32-default-rtdb.firebaseio.com/" 
```

Las siguientes funciones se implementaron para la lectura de los tres sensores que se utilizaron.
Sensor de temperatura LM35:
```C++
void fun_LM35() {
    ADC_VALUE = analogRead(LM35_pin);
    delay(1000);
    c_value = (((float)ADC_VALUE * 3300)/4095.0)/10.0;
    Serial.print("Temperatura: ");
    Serial.print(c_value);
    Serial.println("°C");
    delay(1000);
}
```
Sensor ultrasónico  HC-SR04:
```C++
void fun_Ojitos() {
    // Clears the trigPin
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    
    // Sets the trigPin on HIGH state for 10 micro seconds
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
  
    // Reads the echoPin, returns the sound wave travel time in microseconds
    duration = pulseIn(echoPin, HIGH);
  
    // Calculate the distance
    distanceCm = duration * SOUND_SPEED/2;
  
    // Convert to inches
    distanceInch = distanceCm * CM_TO_INCH;
  
    Serial.print("Distancia (cm): ");
    Serial.println(distanceCm);
    Serial.print("Distancia (inch): ");
    Serial.println(distanceInch);
    delay(500);
}
```
Sensor de presencia PIR:
```C++
void fun_PIR() {
  pinStatePrevious = pinStateCurrent;                           // store old state
  pinStateCurrent = digitalRead(PIN_TO_SENSOR);                 // read new state

  if (pinStatePrevious == LOW && pinStateCurrent == HIGH) {      // pin state change: LOW -> HIGH
    presence = 1;
    Serial.println("Motion detected!");
  } else if (pinStatePrevious == HIGH && pinStateCurrent == LOW) { // pin state change: HIGH -> LOW
    presence = 0;
    Serial.println("Motion stopped!");
  }
  delay(2000);
}
```

Finalmente, dentro del método loop, agregamos el código para le escritura de los valores obtenidos por los sensores, de manera que se manden a la base de datos con el nombre de la variable correspondiente para cada una de ellas y con el tipo de dato que es, flotante, flotante y entera, correspondientemente. 

```C++
        // Write LM35 value
        if (Firebase.RTDB.setFloat(&fbdo, "test/temperatura", c_value)) {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        } else {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }

        // Write Ultrasonic value
        if (Firebase.RTDB.setFloat(&fbdo, "test/distancia", distanceCm)) {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        } else {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }

        // Write PIR value
        if (Firebase.RTDB.setInt(&fbdo, "test/presencia", presence)) {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        } else {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }
```

Dentro del mismo loop, tenemos los métodos para leer los valores desde la base de datos. Para este caso, debido a que los objetos TextBox mandan cadenas de texto a Firebase, se deben de leer como variables tipo "String" para posteriormente ser parseadas como "Int" y así poder manipular ese dato e imprimirlo.
```C++
        
        //Read display number
        if (Firebase.RTDB.getString(&fbdo, "/test/display")) {
            if (fbdo.dataType() == "string") {
                displayVal = fbdo.stringData();
                segment_display(displayVal.toInt());
                Serial.println("Display: " + displayVal);
            }
        } else Serial.println(fbdo.errorReason());
        
        //Read led pwm value
        if (Firebase.RTDB.getString(&fbdo, "/test/led")) {
            if (fbdo.dataType() == "string") {
                ledVal = fbdo.stringData();
                ledcWrite(ledChannel, ledVal.toInt());
                Serial.println("LED: " + ledVal);
            }
        } else Serial.println(fbdo.errorReason());
```

## Resultados: 

## Circuito:

![WhatsApp Image 2022-10-28 at 1 04 43 PM](https://user-images.githubusercontent.com/100607631/198703292-333e284e-39c6-40d2-ac2e-44a2fa008dbf.jpeg)

### Circuito físico:

![WhatsApp Image 2022-10-28 at 10 54 14 AM](https://user-images.githubusercontent.com/100607631/198680927-d6ad33b4-dd51-4630-ad4a-0c40bc278811.jpeg)

### Firebase:

![WhatsApp Image 2022-10-28 at 11 16 29 AM](https://user-images.githubusercontent.com/100607631/198685487-8227ef0f-2d04-44a4-9e80-b8a409f49c13.jpeg)

### AppInventor:

![WhatsApp Image 2022-10-28 at 11 17 19 AM](https://user-images.githubusercontent.com/100607631/198685750-cc70f12f-7b33-4554-a0a7-83c4e7ecfbe5.jpeg)

### App Emulada:

![WhatsApp Image 2022-10-28 at 11 12 37 AM](https://user-images.githubusercontent.com/100607631/198684297-7d2d61c4-2ac1-4e52-bb12-fabf36310c01.jpeg)

## Video 

https://youtube.com/shorts/VdgtaLz_ROc?feature=share







