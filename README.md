# AuthenticationWebApp

AuthenticationWebApp ist eine Windows-Forms-Demoanwendung auf .NET 10. Sie enthaelt eine einfache Bearer-JWT-Erstellung, ein kleines OpenAI-Chatfenster mit einem Werkzeug zum Erzeugen von C#-Klassen sowie eine gemeinsame Datenbibliothek.

## Voraussetzungen

- Windows
- .NET 10 SDK mit Windows-Desktop-Unterstuetzung
- Ein OpenAI-API-Schluessel, wenn die KI-Funktion verwendet werden soll

## Anwendung starten

Im Repository-Stammverzeichnis:

```powershell
dotnet build .\AuthenticationWebApp.slnx
dotnet run --project .\Authentication_UI\AuthenticationUI.csproj
```

Alternativ kann `AuthenticationWebApp.slnx` in Visual Studio geoeffnet und das Projekt `AuthenticationUI` gestartet werden.

## Konfiguration der KI-Funktion

Die KI-Funktion liest den API-Schluessel aus `ApiKey` in `appsettings.json`. Lege dazu lokal die Datei `Authentication_UI\appsettings.json` an:

```json
{
  "ApiKey": "DEIN_OPENAI_API_SCHLUESSEL"
}
```

Die Datei wird beim Build in das Ausgabeverzeichnis kopiert. `appsettings.json` ist in `.gitignore` eingetragen: Fuege keine echten API-Schluessel dem Repository hinzu. Ohne API-Schluessel kann die restliche Anwendung gestartet werden; der Schluessel wird benoetigt, sobald eine KI-Anfrage ausgefuehrt wird.

## Projekte

| Projekt | Beschreibung |
| --- | --- |
| `Authentication_UI` | Windows-Forms-Oberflaeche fuer JWT-Erstellung und KI-Chat. |
| `Authentication_Data` | Gemeinsame Typen `Login` und `OpenAiModels`; wird als NuGet-Paket `AuthenticationData` bereitgestellt. |

Die JWT-Oberflaeche erstellt einen zufaelligen Schluessel, setzt Benutzer-Claims und erzeugt ein signiertes Token mit Ablaufzeit und Audience. Im KI-Fenster kann ein Prompt mit einem der in `OpenAiModels` aufgefuehrten Modelle gesendet werden.

## NuGet-Paket erstellen

```powershell
dotnet pack .\Authentication_Data\AuthenticationData.csproj --configuration Release --output .\Paket
```

Das Paket wird derzeit als `Paket\AuthenticationData.1.0.0.nupkg` abgelegt.

## Hinweise zu Sicherheit und Konfiguration

- Die Anwendung ist eine Demo und kein vollstaendiger Authentifizierungsserver. JWT-Schluessel und Token muessen in einer produktiven Anwendung sicher verwaltet werden.
- `Login.GenerateHashedPassword` verwendet SHA-256 ohne Salt oder Passwort-spezifische Verlangsamung. Dieses Verfahren nicht zur produktiven Speicherung von Passwoertern verwenden; dafuer beispielsweise ASP.NET Core Identitys `PasswordHasher<TUser>` einsetzen.
- Das KI-Codewerkzeug verwendet aktuell einen fest im Quellcode eingetragenen Projektpfad in `Authentication_UI\Tools\ChatBot.cs`. Passe ihn an die lokale Umgebung an, bevor du das Werkzeug zum Schreiben von Dateien verwendest.