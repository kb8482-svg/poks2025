# poks2025 1 domače naloge

#include <stdio.h>      // za printf, scanf
#include <stdlib.h>     // za rand(), srand()
#include <string.h>     // za strlen()
#include <time.h>       // za time() – naključna semena

/* -------------------------------------------------
   Funkcija: hex_digit
   Namen: ustvari ENO naključno HEX številko
   (0 1 2 3 4 5 6 7 8 9 a b c d e f)
   ------------------------------------------------- */
char hex_digit() {
    int r = rand() % 16;   // naključno število 0–15

    if (r < 10) {
        return '0' + r;    // vrnemo 0–9
    } else {
        return 'a' + (r - 10); // vrnemo a–f
    }
}

/* -------------------------------------------------
   Funkcija: generate_uuid
   Namen: generira UUID po obliki:
          xxxxxxxx-xxxx-4xxx-Nxxx-xxxxxxxxxxxx

   - skupine so ločene z '-'
   - "4" pomeni verzijo UUID (verzija 4 = random)
   - "N" mora biti 8, 9, a ali b (varianta)
   ------------------------------------------------- */
void generate_uuid(char *uuid) {
    int i = 0;

    // 8 hex znakov
    for (int k = 0; k < 8; k++)
        uuid[i++] = hex_digit();
    uuid[i++] = '-';

    // 4 hex znaki
    for (int k = 0; k < 4; k++)
        uuid[i++] = hex_digit();
    uuid[i++] = '-';

    // verzija UUID = '4'
    uuid[i++] = '4';
    for (int k = 0; k < 3; k++)
        uuid[i++] = hex_digit();
    uuid[i++] = '-';

    // varianta UUID = 8, 9, a ali b
    int pick = rand() % 4;
    if (pick == 0) uuid[i++] = '8';
    if (pick == 1) uuid[i++] = '9';
    if (pick == 2) uuid[i++] = 'a';
    if (pick == 3) uuid[i++] = 'b';

    for (int k = 0; k < 3; k++)
        uuid[i++] = hex_digit();
    uuid[i++] = '-';

    // zadnjih 12 hex znakov
    for (int k = 0; k < 12; k++)
        uuid[i++] = hex_digit();

    uuid[i] = '\0'; // zaključimo string
}

/* -------------------------------------------------
   Funkcija: crc32
   Namen: izračun CRC32 kontrolne vsote
   ------------------------------------------------- */
unsigned int crc32(unsigned int crc, const unsigned char *buf, size_t len) {
    crc = ~crc; // invertiramo začetno vrednost

    for (size_t i = 0; i < len; i++) {
        crc ^= buf[i];  // XOR med byte in crc

        // Obravnava vsakega od 8 bitov
        for (int j = 0; j < 8; j++) {
            if (crc & 1)
                crc = (crc >> 1) ^ 0xedb88320;
            else
                crc >>= 1;
        }
    }
    return ~crc; // končni CRC, inverzija bitov ker je  crc32 definiran tako, bitwise not
}

/* -------------------------------------------------
   MAIN PROGRAM
   1. Uporabnik vnese število UUID
   2. Za vsak UUID:
      - naredimo 8-mestni serial
      - dodamo UUID
      - izračunamo CRC32
   ------------------------------------------------- */
int main() {
    srand(time(NULL)); // inicializacija generatorja naključnih števil

    int count;

    printf(" UUID število :  ");
    if (scanf("%d", &count) != 1 || count <= 0) {
        printf("! Napaka pri vnosu !\n");
        return 0;
    }

    // glavna zanka
    for (int i = 1; i <= count; i++) {

        // ustvarimo 8-mestno serijsko številko
        char serial_part[9];
        sprintf(serial_part, "%08d", i);

        // generiramo UUID
        char uuid[40];
        generate_uuid(uuid);

        // sestavimo celotno serijsko številko
        char full_serial[60];
        sprintf(full_serial, "%s-%s", serial_part, uuid);

        // izračun CRC32
        unsigned int crc =
            crc32(0xffffffff, (unsigned char*)full_serial, strlen(full_serial));

        // izpis rezultata
        printf("%s %08x\n", full_serial, crc);
    }

    return 0;
}
