# Security Vulnerabilities

Audited: 2026-02-23

## CRITICAL

### [KRYT-1] `delete` na pamięci z `malloc` — niezdefiniowane zachowanie
**Plik:** `lib/Adafruit_Widget/Adafruit_Widget.h:81`

```cpp
delete(_image);       // błąd: _image pochodzi z malloc() (linia 89), nie z new
_image = nullptr;
```

Mieszanie `malloc()`/`free()` z `delete` to undefined behavior w C++. Na ESP32 może to uszkodzić stertę (heap corruption), prowadząc do nieprzewidywalnych crashy lub przejęcia przepływu wykonania.

**Naprawa:** zamienić `delete(_image)` na `free(_image)`.

---

### [KRYT-2] Brak sprawdzenia wyniku `malloc()` — zapis pod adres NULL
**Plik:** `lib/Adafruit_Widget/Adafruit_Widget.h:89–90`

```cpp
_image = (char *) malloc(sizeof(char) * length);
Base64.decode(_image, input, image.length());   // jeśli malloc zwrócił NULL → crash
```

ESP32 ma ~320 KB RAM. Jeśli sterta jest rozdrobniona lub zajęta, `malloc()` zwróci `NULL`. Zapis pod `NULL` powoduje reset watchdoga lub zapis pod adres 0 — co na ESP32 bez MMU może nadpisać dane systemowe.

**Naprawa:** dodać `if (!_image) return;` po `malloc()`.

---

### [KRYT-3] Wyciek pamięci przy wielokrotnym wywołaniu `setImage()`
**Plik:** `lib/Adafruit_Widget/Adafruit_Widget.h:76–90`

```cpp
void setImage(String image, uint16_t width, uint16_t height) {
    // ...
    _image = (char *) malloc(sizeof(char) * length);  // stara wartość _image nigdy nie jest free'd
```

Przy każdym żądaniu HTTP zawierającym obraz, poprzedni bufor jest gubiony. Po kilkudziesięciu żądaniach sterta się wyczerpuje → reset urządzenia (DoS).

**Naprawa:** przed `malloc()` wywołać `free(_image); _image = nullptr;`.

---

### [KRYT-4] `image_width`/`image_height` to `uint8_t`, ale przyjmują wartości z JSON bez ograniczeń
**Pliki:** `lib/Adafruit_Widget/Adafruit_Widget.h:127–128`, `src/main-server.cpp:62`

```cpp
// .h:
uint8_t _image_width;   // max 255
uint8_t _image_height;  // max 255

// main-server.cpp:
widget.setImage(String(document["image"] | ""), document["image_width"] | 0, document["image_height"] | 0);
```

Napastnik może wysłać `"image_width": 300` → cicha obcinacja do 44 (300 mod 256). `drawBitmap()` zostanie wywołane z błędnymi wymiarami, ale poprawnym (lub większym) buforem — odczyt poza buforem (out-of-bounds read z bufora sterty).

**Naprawa:** walidować `image_width` i `image_height` w `main-server.cpp` przed przekazaniem do `setImage()`.

---

## HIGH

### [WYS-1] Podział przez zero w `advanceFrame()` i `flash()`
**Plik:** `lib/Adafruit_Widget/Adafruit_Widget.cpp:73, 84`

```cpp
delay(1000 / _speed);                     // crash gdy _speed == 0
if (_flash && _frame % (_speed / 2) == 0) // modulo 0 gdy _speed <= 1
```

`setSpeed()` nie waliduje wejścia. Żądanie `"speed": 0` powoduje dzielenie przez zero → undefined behavior (na ESP32 zazwyczaj reset).

**Naprawa:** w `setSpeed()` dodać `if (speed < 2) speed = 2;` (lub `speed = max(speed, 2)`).

---

### [WYS-2] Nieskuteczne sprawdzenie rozmiaru payloadu — TOCTOU
**Plik:** `src/main-server.cpp:53–60`

```cpp
if (client.available() > MAX_PAYLOAD_SIZE) {
    // odrzuć
} else if (client.available()) {
    client.find(HTTP_SEPARATOR);      // konsumuje nagłówki HTTP
    deserializeJson(document, client); // czyta resztę ze streamu
```

`client.available()` zwraca liczbę bajtów *aktualnie* w buforze TCP — nie całkowitą długość żądania. Przez TCP slow-send napastnik może przesłać porcjami więcej niż 4 KB. Brak też sprawdzenia wartości zwróconej przez `client.find()` — jeśli w żądaniu nie ma `\r\n\r\n`, parser JSON dostanie nagłówki HTTP jako wejście.

**Naprawa:** sprawdzić nagłówek `Content-Length` i odrzucić żądanie, jeśli przekracza limit; sprawdzać wartość zwróconą przez `client.find()`.

---

### [WYS-3] Brak synchronizacji między taskiem keepalive a główną pętlą
**Plik:** `lib/Adafruit_BigClock/Adafruit_BigClock.cpp:34, 43–56, 136–142`

```cpp
// Task keepalive (priorytet 2):
spi[BOARD_TOP]->setKeepalive(HIGH);

// Główna pętla (priorytet 1):
_spi[board]->setLatch(HIGH);
_spi[board]->transfer(...);
```

Brak mutexa na obiektach `Adafruit_BigClockSPI`. Keepalive i `displayBoard()` współdzielą te same wskaźniki SPI — równoczesne wywołania GPIO w środku transmisji SPI mogą zakłócić timing sygnałów.

**Naprawa:** dodać `SemaphoreHandle_t` (FreeRTOS mutex) i oplatać dostęp do `_spi` w `displayBoard()` oraz `keepaliveCallback()`.

---

## MEDIUM

### [ŚR-1] Brak jakiegokolwiek uwierzytelnienia HTTP
**Plik:** `src/main-server.cpp:15, 52`

Każdy w sieci WiFi może wysłać dowolne polecenie. Brak API key, IP whitelist ani żadnej kontroli dostępu. W środowisku hackspace'u (sieć gości?) to realne ryzyko wandalizmu.

---

### [ŚR-2] Potencjalny integer overflow w obliczeniu długości bufora Base64
**Plik:** `lib/Adafruit_Widget/Adafruit_Widget.h:87`

```cpp
auto length = Base64.decodedLength(input, image.length()) + 1;
```

Jeśli `decodedLength()` zwróci wartość bliską `SIZE_MAX` (błąd), `+ 1` owija do 0 → `malloc(0)` → mały blok → `decode()` przepełnia bufor (heap overflow).

**Naprawa:** walidować wynik `decodedLength()` przed dodaniem 1 i przed `malloc()`.

---

### [ŚR-3] WDT timeout dla bardzo długiego tekstu
**Plik:** `lib/Adafruit_Widget/Adafruit_Widget.cpp:153`

```cpp
while (s[end]) {
    // ...
    end++;
}
```

Arduino `String::operator[]` poza zakresem zwraca `'\0'` (nie UB), więc pętla się zatrzyma. Jednak dla bardzo długiego tekstu (np. kilka KB) czas przetwarzania może spowodować timeout watchdoga (WDT reset).

**Naprawa:** ograniczyć długość tekstu w `main-server.cpp` przed przekazaniem do `setText()`.

---

## LOW

### [NISKIE-1] Poświadczenia WiFi w plain-text w binarce firmware
Plik `src/Credentials.h` jest w `.gitignore` — dobrze. Jednak skompilowana binarka zawiera SSID i hasło WiFi w postaci jawnej. Ktoś z fizycznym dostępem do urządzenia może je odczytać narzędziami jak `esptool.py read_flash`.

---

### [NISKIE-2] Brak HTTPS / szyfrowania transportu
Komendy przesyłane są przez HTTP (port 80) bez szyfrowania. W sieci hackspace'u sniffing jest trywialny.

---

## Podsumowanie

| ID | Opis | Dotkliwość |
|----|------|------------|
| KRYT-1 | `delete` na `malloc` — UB / heap corruption | Krytyczne |
| KRYT-2 | Brak sprawdzenia `malloc()` → zapis pod NULL | Krytyczne |
| KRYT-3 | Memory leak przy każdym żądaniu z obrazem | Krytyczne |
| KRYT-4 | `uint8_t` overflow dla wymiarów obrazu | Krytyczne |
| WYS-1 | Dzielenie przez zero (`speed=0`) | Wysokie |
| WYS-2 | TOCTOU przy sprawdzaniu rozmiaru payloadu | Wysokie |
| WYS-3 | Brak synchronizacji keepalive vs SPI | Wysokie |
| ŚR-1 | Brak uwierzytelnienia HTTP | Średnie |
| ŚR-2 | Integer overflow w Base64 length | Średnie |
| ŚR-3 | WDT timeout dla długiego tekstu | Średnie |
| NISKIE-1 | Poświadczenia WiFi w binarce | Niskie |
| NISKIE-2 | Brak HTTPS | Niskie |
