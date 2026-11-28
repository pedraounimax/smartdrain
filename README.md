#include <WiFi.h>
#include <WiFiMulti.h>
#include <HTTPClient.h>


const char* ssid1 = "iPhone de Pedrao";          // hotspot do celular (use a banda 2,4 GHz)
const char* senha1 = "123456789";
WiFiMulti wifiMulti;
const char* writeAPIKey = "D4U0C5XJ91A8OSUS";

#define TRIG_PIN 17
#define ECHO_PIN 16
#define LED_VERMELHO 32
#define LED_AMARELO 25
#define LED_VERDE 33

const unsigned long INTERVALO_ENVIO  = 15500;
const unsigned long INTERVALO_LEITURA = 200;  
const unsigned long TENTAR_DE_NOVO    = 3000;  


const float DISTANCIA_MAXIMA = 20.0;

const float LIMITE_CRITICO = 6.0;    
const float LIMITE_ATENCAO = 12.0;   

int estadoAtual = 0;
float distanciaAtual = 0;
unsigned long ultimaLeitura = 0;
unsigned long proximoEnvio = 0;  

float medirDistancia() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  
  long duracao = pulseIn(ECHO_PIN, HIGH, 30000);
  if (duracao == 0) return -1;

  float d = duracao * 0.0343 / 2;
  if (d > DISTANCIA_MAXIMA) d = DISTANCIA_MAXIMA;  
  return d;
}

int classificar(float d) {
  if (d <= LIMITE_CRITICO) return 3;   
  if (d <  LIMITE_ATENCAO) return 2;   
  return 1;                            
}

void atualizarLeds(unsigned long agora) {
  static unsigned long ultimoPisca = 0;
  static bool aceso = false;

  unsigned long metade = (estadoAtual == 3) ? 100 : 400;  
  if (agora - ultimoPisca >= metade) {
    ultimoPisca = agora;
    aceso = !aceso;
  }

  digitalWrite(LED_VERDE,    estadoAtual == 1);
  digitalWrite(LED_AMARELO,  estadoAtual == 2 && aceso);
  digitalWrite(LED_VERMELHO, estadoAtual == 3 && aceso);
}

void conectarWiFi() {
  Serial.print("Conectando ao Wi-Fi");
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);          
  wifiMulti.addAP(ssid1, senha1);

  while (wifiMulti.run() != WL_CONNECTED) {
    delay(300);
    Serial.print(".");
  }
  Serial.println();
  Serial.print("Conectado em: ");
  Serial.println(WiFi.SSID());
  Serial.print("IP: ");
  Serial.println(WiFi.localIP());
}

bool enviarThingSpeak(float distancia, int nivel) {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Wi-Fi caiu. Reconectando...");
    wifiMulti.run();             
    return false;
  }

  String url = "http://api.thingspeak.com/update?api_key=";
  url += writeAPIKey;
  url += "&field1=" + String(distancia, 1);  
  url += "&field2=" + String(nivel);         
  url += "&field3=" + String(nivel);

  HTTPClient http;
  http.setConnectTimeout(3000);
  http.setTimeout(3000);
  http.begin(url);

  int codigo = http.GET();
  String corpo = (codigo > 0) ? http.getString() : "";
  http.end();

  if (codigo == 200 && corpo.toInt() > 0) {
    Serial.print(">>> Enviado! Entrada #");
    Serial.println(corpo);
    return true;
  }

  Serial.print(">>> Envio recusado ou falhou. HTTP ");
  Serial.print(codigo);
  Serial.print(" | resposta: ");
  Serial.println(corpo);
  return false;
}

void setup() {
  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_VERMELHO, OUTPUT);
  pinMode(LED_AMARELO, OUTPUT);
  pinMode(LED_VERDE, OUTPUT);

  conectarWiFi();

  Serial.println("==============================");
  Serial.println("       SMARTDRAIN");
  Serial.println("==============================");
}

void loop() {
  unsigned long agora = millis();

  if (agora - ultimaLeitura >= INTERVALO_LEITURA) {
    ultimaLeitura = agora;
    float d = medirDistancia();

    if (d < 0) {
      estadoAtual = 0;
      Serial.println("Erro na leitura do sensor");
    } else {
      distanciaAtual = d;
      estadoAtual = classificar(d);
      Serial.print("Distancia: ");
      Serial.print(d);
      Serial.print(" cm | STATUS: ");
      Serial.println(estadoAtual == 1 ? "NORMAL" : estadoAtual == 2 ? "ATENCAO" : "CRITICO");
    }
  }

  atualizarLeds(agora);

  if (estadoAtual != 0 && (long)(agora - proximoEnvio) >= 0) {
    bool ok = enviarThingSpeak(distanciaAtual, estadoAtual);
    proximoEnvio = millis() + (ok ? INTERVALO_ENVIO : TENTAR_DE_NOVO);
  }
}
