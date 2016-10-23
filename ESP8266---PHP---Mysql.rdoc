Segue o código ESP:
/*
 *  This sketch sends a message to a TCP server
 *
 */
#include <string>
#include <ESP8266HTTPClient.h>
#include <ESP8266WiFi.h>
#include <ESP8266WiFiMulti.h>
ESP8266WiFiMulti WiFiMulti;
#define USE_SERIAL Serial

char rssi;

void setup() {
   Serial.begin(115200);
    USE_SERIAL.begin(115200);
// Open serial communications and wait for port to open:
   while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }
  Serial.println("Started");

  // Set WiFi to station mode and disconnect from an AP if it was previously connected
  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
  delay(100);
    // We start by connecting to a WiFi network
    WiFiMulti.addAP("ssid", "senha");
    Serial.println();
    Serial.println();
    Serial.print("Wait for WiFi... ");
    while(WiFiMulti.run() != WL_CONNECTED) {
        Serial.print(".");
        delay(500);
    }
    Serial.println("");
    Serial.println("WiFi connected");
    Serial.println("IP address: ");
    Serial.println(WiFi.localIP());
    delay(500);
}
void loop() {
 Serial.println("IP address: ");
    Serial.println(WiFi.localIP());
    int n = WiFi.scanNetworks();
  Serial.print("T: ");
  Serial.println(millis());
  Serial.print(WiFi.macAddress());
  Serial.print("N: ");
  Serial.println(n);

int tempo_conv = millis();
String tempo = String(tempo_conv);  
  if (n > 0)
  {
    for (int i = 0; i < n; ++i)
    {
      Serial.print(i);
      Serial.print(": ");
      Serial.print(WiFi.BSSIDstr(i));
      Serial.print(": ");
      HTTPClient http;
       int rssi_conv = WiFi.RSSI(i);//Variável rssi_conv recebe valor de rssi como inteiro para conversão      
      String ap_mac = (WiFi.BSSIDstr(i));
      String rssi = String(rssi_conv); //Converte o RSSI de Inteiro para String
       String esp_mac = (WiFi.macAddress());
      String str = "rssi=" + rssi + "&ap_mac=" + ap_mac + "&tempo=" + tempo + "&esp_mac=" + esp_mac; //Variável str recebe os valores para serem passados via post
       USE_SERIAL.print("[HTTP] begin...\n");
       http.begin("http://IPDOSERVIDOR/teste.php");//TROQUE O IPDOSERVIDOR PARA O IP DO SEU SERVIDOR WEB
       http.addHeader("Content-type", "application/x-www-form-urlencoded");
       int httpCode = http.POST(str);
       Serial.println(httpCode); 
       String conteudo = http.getString();
       Serial.println(conteudo);  
       http.end();
       }
    }
   }
 
  // Wait before scanning again
