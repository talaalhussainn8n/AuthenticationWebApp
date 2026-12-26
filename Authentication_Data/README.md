# AuthenticationData

Eine kleine .NET-Bibliothek mit dem `Login`-Datenmodell und Konstanten fuer OpenAI-Modellnamen.

## Installation

```sh
dotnet add package AuthenticationData --version 1.0.0
```

Das Paket zielt auf `net10.0`.

## Verwendung

Die Typen liegen im Namespace `AuthenticationData`:

```csharp
using AuthenticationData;

var login = new Login(
	name: "alice",
	emailAdresse: "alice@example.com",
	telephonenummer: "+49 123 456789",
	pasword: "example-password",
	benutzer: "user");

Console.WriteLine(login.Username);
Console.WriteLine(OpenAiModels.Gpt5Mini);
```

`Login` stellt die Eigenschaften `Username`, `EmailAdresse`, `Phonenummer`, `Password` und `Benutzer` bereit. `OpenAiModels` definiert Konstanten fuer die Modellnamen `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `o3` und `o4-mini`.

## Passwort-Hashing

`Login.GenerateHashedPassword(string)` liefert einen Base64-kodierten SHA-256-Hash. SHA-256 allein ist kein geeignetes Verfahren, um Passwoerter fuer die produktive Speicherung zu hashen: Es verwendet weder Salt noch einen absichtlich langsamen Passwort-Hashing-Algorithmus. Fuer neue Anwendungen sollte stattdessen beispielsweise ASP.NET Core Identitys `PasswordHasher<TUser>` verwendet werden.