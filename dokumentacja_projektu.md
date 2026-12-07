# PL
# Dokumentacja interfejsu API Fantasy Football SportsWorldCentral (SWC)
Dziękujemy za korzystanie z interfejsu API SportsWorldCentral. To kompleksowe rozwiązanie dostępu do danych z naszej strony fantasy football, które można w przyszłości umieścić na stronie internetowej np. www.sportsworldcentral.com.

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
Jeśli korzystasz z języka Python, możesz użyć zestawu PySWC SDK do komunikacji z naszym interfejsem API. Pełne informacje znajdziesz [tutaj](opis_sdk.md).



# ANG

# Sports World Central(SWC) Fantasy Football API Documentation

Thanks for using the Sports World Central API. This is your one-stop-shop for accessing data from our fantasy football website.

## Table of Contents

- [Public API](#public-api)
- [Getting Started](#getting-started)
  - [Analytics](#analytics)
  - [Player](#player)
  - [Scoring](#scoring)
  - [Membership](#membership)
- [Terms of Service](#terms-of-service)
- [Example Code](#example-code)
- [Software Development Kit (SDK)](#software-development-kit-sdk)

## Public API

Our API is hosted at [API URL]/([API URL]/). 

You can access the interactive documentation at [[API URL]/docs]([API URL]/docs).

You can view the OpenAPI Specification (OAS) file at [[API URL]/openapi.json]([API URL]/openapi.json).

## Getting Started

Since all of the data is public, the SWC API doesn't require any authentication. All of the the following data is available using GET endpoints that return JSON data.

### Analytics

Get information about health of the API and counts of leagues, teams, and players.

### Player
You can get a list of an NFL players, or search for an individual player by player_id.

### Scoring

You can get a list of NFL player performances, including the fantasy points they scored using SWC league scoring.

### Membership
Get information about all the SWC fantasy football leagues and the teams in them.

## Terms of Service

By using the API, you agree to the following terms of service:

- **Usage Limits**: You are allowed up to 2000 requests per day. Exceeding this limit may result in your API key being suspended.
- **Data Ownership**: You can use the data however you like as long as you give credit to Sports World Central.
- **No Warranty**: We don't provide any warranty of the API or its operations.

## Example Code

Here is some Python example code for accessing the health check endpoint:

```
import httpx

HEALTH_CHECK_ENDPOINT = "/"
    
with httpx.Client(base_url=self.swc_base_url) as client:
    response = client.get(self.HEALTH_CHECK_ENDPOINT)
    print(response.json())
```

## Software Development Kit (SDK)

If you are a Python user, you can use the PySWC SDK to interact with our API. Full information is available [here](opis_sdk.md).
