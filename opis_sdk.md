# PL

# Zestaw narzędzi programistycznych (SDK) swcpy
To jest zestaw SDK dla Pythona do komunikacji z interfejsem API SportsWorldCentral Football, stworzony na potrzeby książki [Interfejsy API w AI i Data Science](https://handsonapibook.com).

## Instalacja swcpy
Aby zainstalować ten zestaw SDK w swoim środowisku, należy wykonać następujące polecenie:
`pip install swcpy@git+https://github.com/JaniMaker/API0_ligi_fantasy_football_Portfolio#subdirectory=sdk`

## Przykład użycia
To SDK obsługuje wszystkie punkty końcowe (endpointy) interfejsu API SWC, a także umożliwia pobieranie  pełnych zbiorów danych fantasy SWC w formacie CSV.

### Ustawianie podstawowego adresu URL dla API
SDK wyszukuje w zmiennych środowiskowych `SWC_API_BASE_URL`. Zalecanym sposobem ustawienia podstawowego adresu URL dla API SWC jest utworzenie w katalogu projektu pliku `.env` z następującą zawartością::

```
SWC_API_BASE_URL={URL Twojego API}
```

Wartość tę można również ustawić jako zmienną środowiskową w środowisku, w którym korzystasz z pakietu SDK, lub przekazać ją jako parametr do metody `SWCConfig()`.

### Przykład użycia standardowych funkcji API
Oto przykład wywołania funkcji pakietu SDK dla standardowych punktów końcowych API:

```python
from swcpy import SWCClient
from swcpy import SWCConfig

config = SWCConfig(swc_base_url="http://0.0.0.0:8000", backoff=False)
client = SWCClient(config)    
leagues_response = client.list_leagues()
print(leagues_response)
```

### Przykład użycia funkcji do pobierania pełnych plików danych

Punkt końcowy służący do pobierania pełnych plików danych zwraca obiekt typu `bytes`. Oto przykład zapisywania pliku w lokalnym systemie plików danych z punktu końcowego pobierania pełnych plików danych:

```python
import csv
import os
from io import StringIO

config = SWCConfig()
client = SWCClient(config)

"""Testy pobierania zbiorczych danych o zawodnikach z użyciem SDK"""
player_file = client.get_bulk_player_file()

# Zapisanie pliku na dysku w celu weryfikacji jego pobrania
output_file_path = data_dir + 'players_file.csv'
with open(output_file_path, 'wb') as f:
    f.write(player_file)
```


# ANG

# swcpy software development kit (SDK)
This is the python SDK to to interact with the SportsWorldCentral Football API, which was created for the book [Hands-On APIs for AI and Data Science](https://handsonapibook.com).

## Installing swcpy

To install this SDK in your environment, execute the following command:

`pip install swcpy@git+https://github.com/JaniMaker/API0_ligi_fantasy_football_Portfolio#subdirectory=sdk`
`pip install swcpy@git+https://github.com/{owner of repo}/portfolio-project#subdirectory=sdk`

## Example Usage

This SDK implements all the endpoints in the SWC API, in addition to providing bulk downloads of the SWC fantasy data in CSV format.

### Setting base URL for the API
The SDK looks for a value of `SWC_API_BASE_URL` in the environment. The preferred method for setting the base URL for the SWC API is by creating a Python `.env` file in your project directory with the following value:

```
SWC_API_BASE_URL={URL of your API}
```

You may also set this value as an environment variable in the environment you are using the SDK, or pass it as a parameter to the `SWCConfig()` method.


### Example of normal API functions

To call the SDK functions for normal API endpoints, here is an example:

```python
from swcpy import SWCClient
from swcpy import SWCConfig

config = SWCConfig(swc_base_url="http://0.0.0.0:8000",backoff=False)
client = SWCClient(config)    
leagues_response = client.list_leagues()
print(leagues_response)
```

### Example of bulk data functions

The build data endpoint return a bytes object. Here is an example of saving a file locally from a bulk file endpoint:

```python
import csv
import os
from io import StringIO

config = SWCConfig()
    client = SWCClient(config)    

    """Tests bulk player download through SDK"""
    player_file = client.get_bulk_player_file()


    # Write the file to disk to verify file download
    output_file_path = data_dir + 'players_file.csv'
    with open(output_file_path, 'wb') as f:
        f.write(player_file)
```