//header.h
#include <iostream>
#include <windows.h>
#include <iomanip>
#include <stdlib.h>
#include <stdio.h>
#include <string>
#include <conio.h>
using namespace std;
//#include <time.h>
#include <ctime>

//carta.h
class Carta {
	private:
		int ndeck;//num del deck

		int deck[4][13]; // represents deck of cards
		int mano[5][2]; //represents hand
		int dealersHand[5][2];
		int temp[5][2];
		const char *palo[4] = { "corazon","espada","trebol","pino" };//inicializa vector de palos
		char *simbolo[13] = { "A","2","3","4","5","6","7","8","9","10","J","Q","K" };//inicializa vector simbolos

		//int handValue;
		//int dealersHandValue;

		//int cardCounter[13]; //counts how many cards of each face a hand contains
		//int suitCounter[4]; //counts how many cards of each suit a hand contains
		//int cardCounter2[4][13]; //includes face and suit

		//int pairs;
		//int twoPairs;
		//int threes;
		//int fours;
		//int flushes;
		//int straights;
		//int fullHouses;
		//int straightFlushes;
		//int royalFlushes;

		public:
		Carta();
		~Carta();
		void revolver();
		void repartir();
		void resetdeck();




}; // end class DeckOfCards

//carta.cpp

#include "Carta.h"
#include "Header.h"
Carta::Carta() {
	srand(time(0));//genera num random
}

Carta::~Carta(){};

void Carta::resetdeck() {
	//recorre la matric(deck)
		for (int fila = 0; fila <4; fila++)
		{
			for (int column = 0; column < 13; column++)
			{
				deck[fila][column] = 0;
			}
		}
	
}

void Carta::revolver() {
	resetdeck();

	int fil;
	int columna;


	// for each of the 52 cards, choose slot of deck randomly
	for (int cartas = 1; cartas <= 52; cartas++)
	{
	// choose new random location until unoccupied slot found
		do
		{
			fil = rand() % 4;
			columna = rand() % 13;
		} while (deck[fil][columna] != 0);

		// place card number in chosen slot of deck
		deck[fil][columna] = cartas;
	}
}


void Carta::repartir() {
	for (int cartas = 1; cartas <= 52; cartas++)// for each of the 52 cards
	{

		for (int fila = 0; fila <= 3; fila++) //loop through rows of Deck
		{

			for (int column = 0; column <= 12; column++)// loop through columns of wDeck for current row
			{

				if (deck[fila][column] == cartas)
					// if slot contains current card, display card
				{
					cout << setw(5) << right << simbolo[column]
						<< " of " << setw(8) << left << palo[fila];
				//		<< (cartas % 2 == 0 ? '\n' : '\t');compile sin comentar y comentado
				}
			}
		}
	}
}



//main


#include"Carta.h"
#include"Header.h"



int main(){
Carta c;
string nombre;


cout << " ### ##                         " << endl;
cout << " #     #  ####  #    # ###### #####" << endl;
cout << " #     # #    # #   #  #      #    #" << endl;
cout << " ######  #    # ####   #      ######" << endl;
cout << " #       #    # # #    #####  # ## " << endl;
cout << " #       #    # #  #   #      #  #" << endl;
cout << " #         ##  #    #  #####  #   #" << endl << endl;

cout << "jugador 1: "; getline(cin, nombre);

cout << "EMPIEZA EL JUEGO!" << endl << endl;
getchar();
c.revolver();
c.repartir();
system("pause");
return 0;
}