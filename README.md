#define ENA

#define ENB 12

#define IN 1 15

#define IN 2 13

#define IN 3 2

#define IN_4 0

GPI014(D5)

GPI012 (D6)

GPI015 (D8)

GPI013 (D7)

GPI02 (D4)

GPI00(D3)

// Enable/speed motors Right

// Enable/speed motors Left

// L298N in1 motors Right

// L298N in2 motors Right

// L298N in3 motors Left

// L298N in4 motors Left

#include <ESP8266WiFi.h>

#include <WiFiclient.h>

#include <ESP8266WebServer.h>

//string to store app command state. // 400 - 1023.

String command;

int speedcar = 800;

int speed_Coeff = 3;

const char* ssid = "NodeMCU Car"; ESP8266WebServer server(80);

void setup() {

pinMode (ENA, OUTPUT); pinMode (ENB, OUTPUT); pinMode (IN_1, OUTPUT); pinMode (IN_2, OUTPUT); pinMode (IN_3, OUTPUT); pinMode (IN_4, OUTPUT);

Serial.begin(115200);

// Connecting WiFi

WiFi.mode(WIFI_AP); WiFi.softAP(ssid);

IPAddress myIP = WiFi.softAPIP(); Serial.print("AP IP address: "); Serial.println(myIP);

Starting WEB-server

server.on ("/", HTTP_handleRoot ); server.onNotFound (HTTP_handleRoot ); server.begin();

void goAhead(){

digitalwrite(IN_1, LOW); digitalwrite(IN_2, HIGH); analogwrite (ENA, speedCar);

digitalwrite(IN_3, LOW); digitalwrite(IN_4, HIGH); analogwrite(ENB, speedCar);

void goBack(){

digitalwrite(IN_4, LOW); analogwrite(ENB, speedCar);

}

void goRight(){

digitalwrite (IN_1, HIGH); digitalwrite(IN_2, LOW); analogwrite(ENA, speedCar);

digitalwrite(IN_3, LOW); digitalwrite (IN_4, HIGH); analogwrite(ENB, speedCar);

void goLeft(){

digitalwrite(IN_1, LOW); digitalwrite (IN_2, HIGH); analogwrite(ENA, speedCar);

digitalwrite(IN_3, HIGH); digitalwrite(IN_4, LOW); analogwrite(ENB, speedCar);

void goAheadRight(){

}

digitalwrite (IN_1, LOW); digitalwrite (IN_2, HIGH); analogwrite(ENA, speedcar/speed_Coeff);

digitalwrite(IN_3, LOW); digitalwrite (IN_4, HIGH); analogwrite(ENB, speedcar);

void goAheadLeft(){

}

digitalwrite(IN_1, LOW); digitalwrite(IN_2, HIGH); analogwrite(ENA, speedCar);

digitalwrite(IN_3, LOW); digitalwrite (IN_4, HIGH); analogwrite(ENB, speedCar/speed_Coeff);

void goBackRight(){

digitalwrite(IN_1, HIGH);

digitalwrite(IN_2, LOW);

analogwrite(ENA, speedCar/speed_Coeff);

digitalwrite (IN_3, HIGH); digitalwrite(IN_4, LOW); analogwrite(ENB, speedCar);

}

void goBackLeft(){

digitalwrite (IN_1, HIGH); digitalwrite(IN_2, LOW); analogwrite (ENA, speedCar);

digitalwrite (IN_3, HIGH); digitalwrite(IN_4, LOW); analogwrite(ENB, speedCar/speed_Coeff);

void stopRobot(){

}

digitalwrite(IN_1, LOW); digitalwrite(IN_2, LOW); analogwrite(ENA, speedCar);

digitalwrite(IN_3, LOW); digitalwrite(IN_4, LOW); analogwrite(ENB, speedCar);

void loop() {

server.handleclient();

if (command ==

"4")

speedcar = 680;

command = server.arg("State");

if (command == "F") goAhead();

else if (command == "B") goBack();

else if (command == "L") goLeft();

else if (command == "R") goRight();

else if (command == "I") goAheadRight();

else if (command == "G") goAheadLeft();

else if (command == "J") goBackRight();

else if (command == "H") goBackLeft();

else if (command == "0") speedcar = 400;

else if (command == "1") speedcar = 470;

else if (command == "2") speedcar = 540;

else if (command == "3") speedcar = 610;

else

else if (command == "5") speedcar = 750;

else if (command == "6") speedcar = 820;

else if (command == "7") speedcar = 890;

else if (command == "8") speedcar = 960;

else if (command == "9") speedcar = 1023;

else if (command == "S") stopRobot();

void HTTP_handleRoot (void) {

if( server.hasArg("State") ){

Serial.println(server.arg("State"));

server.send (200, "text/html", "" ); delay(1);
}

digitalwrite(IN_1, HIGH); digitalwrite(IN_2, LOW); analogwrite(ENA, speedcar);

digitalwrite(IN_3, HIGH);
