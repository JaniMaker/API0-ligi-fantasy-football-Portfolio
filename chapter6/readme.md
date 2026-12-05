# Dokumentacja interfejsu API Fantasy Football SportsWorldCentral (SWC)
Dziękujemy za korzystanie z interfejsu API SportsWorldCentral. To kompleksowe rozwiązanie dostępu do danych z naszej strony fantasy football, **www.sportsworldcentral.com**.

## Spis treści
- [Public API](#public-api)
- [Getting Started](#getting-started)
  - [Analytics](#analytics)
  - [Player](#player)
  - [Scoring](#scoring)
  - [Membership](#membership)
- [Terms of Service](#terms-of-service)
- [Example Code](#example-code)
- [Software Development Kit (SDK)](#software-development-kit-sdk)

Polskie odpowiedniki:
- [Api publiczne](#api-publiczne)
- [Pierwsze kroki](#pierwsze-kroki)
    - [Analityka](#analityka)
    - [Zawodnik](#zawodnik)
    - [Punktacja](#punktacja)
    - [Członkostwo](#czlonkostwo)
- [Warunki korzystania z usługi](#warunki-korzystania-z-uslugi)
- [Przykładowy kod](#przykladowy-kod)
- [Zestaw narzędzi programistycznych (SDK)](#zestaw-narzedzi-programistycznych-sdk)

## Publiczny interfejs API
Interfejs API może być wdrożony w chmurze przy pomocy stworzonego obrazu kontenera.

## Pierwsze kroki
Dziękujemy za korzystanie z API SportsWorldCentral. to Twoje kompleksowe rozwiązanie dostęu do danych z naszej strony internetowej poświęconej rozrywkom e-sportowym, **www.sportsworldcentral.com**.

Ponieważ wszystkie dane są publiczne, API SWC nie wymaga żadnego uwierzytelniania. Wszystkie poniższe dane są dostępne za pomocą punktó końcowych GET, które zwracają dane w formacie JSON.

## Analityka
Uzyskaj informacje o stanie API oraz liczbie lig, drużyn i zawodników.

## Zawodnik
Możesz pobrać listę wszystkich zawodników NFL lub wyszukać konretnego zawodnika po jego identyfikatorze )player_id).

## Punktacja
Możesz pobraćlistę wyników zawodników NFL, w tym zdobyte przez nich punkty fantasy według systemu punktacji lig SWC.

## Członkostwo
Uzyskaj informacje i wszystkich ligach fantasy football SWC i uczestniczących w nich drużynach.

## Warunki korzystania
Korzystając z API, zgadzasz się na następujące warunki:
- **Limity użytkowania**: Możesz wykonać do 2000 zapytań dziennie. Przekroczenie tego limitu może skutkować zawieszeniem Twojego klucza API.
- **Brak gwarancji**: Nie udzielamy żadnych gwarancji dotyczących działania API.

## Przykładowy kod
Oto przykłądowy kod w Pythonie do sprawdzenia stanu API:

```
import httpx

HEALTH_CHECK_ENDPOINT = "/"
    
with httpx.Client(base_url=self.swc_base_url) as client:
    response = client.get(self.HEALTH_CHECK_ENDPOINT)
    print(response.json())
```

## Zestaw narzędzi programistycznych (SDK)
*Wkrótce dostępny*

Sprawdź później, aby uzyskać dostęp do SDK w Pythonie dla naszego API.