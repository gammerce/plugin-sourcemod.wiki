Edytujemy plik: `csgo/addons/sourcemod/configs/databases.cfg` dopisując nową bazę 
```
"shopsms"
{
	"driver"		"default"
	"host"			"adres bazy"
	"database"		"nazwa bazy"
	"user"			"uzytkownik"
	"pass"			"haslo"
	//"timeout"		"0"
	"port"			"3306"
}
```
**host** - podajemy tutaj IP bazy danych / strony WWW sklepu


Pamiętaj, że domyślnie serwery z silnikiem SOURCEMOD hibernują się, gdy nikogo na nich nie ma. Dlatego też nie zdziw się, jak po zmianie mapy plugin nie wypisze informacji o prawidłowej walidacji licencji.