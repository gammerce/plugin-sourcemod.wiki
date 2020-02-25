Wraz z wersją pluginu [__3.9.0__](https://github.com/gammerce/plugin-sourcemod/releases/tag/3.9.0) zmienił się sposób konfiguracji serwera.

### Co nowego
Od teraz zamiast podawać dane do bazy danych, wystarczy podać adres sklepu i token serwera. Służą do tego poniższe CVARy
```
// Server token.
// -
// Default: ""
shopsms_token "unikalny-token-serwera"

// Shop URL address.
// -
// Default: ""
shopsms_url "https://przykladowy-adres-sklepu.pl"
```

Shop URL address - należy podać pełny adres URL naszego sklepu np. `https://sklep.sklep-sms.pl`

Server token - można wygenerować w zakładce **Serwery** w ACP. Przy danym serwerze należy rozwinąć listę akcji, a następnie wybrać opcję **Wygeneruj nowy token**. Przykładowy token: `deb1431060a0241525f3734e865b2650`

---

Zmiany należy wprowadzić w pliku `csgo/cfg/sourcemod/shopsms.cfg`. Poniżej znajduje się przykładowy, prawidłowo wypełniony plik konfiguracyjny:
```
// On(1) / Off(0) information about shop on chat.
// -
// Default: "1"
shopsms_commercial "1"

// Commands that open the shop ( without '!' or '/' ). Up to 32 commands, 16 chars each.
// -
// Default: "shopsms,sklepsms"
shopsms_shop_commands "shopsms,sklepsms"

// Server token.
// -
// Default: ""
shopsms_token "deb1431060a0241525f3734e865b2650"

// Shop URL address.
// -
// Default: ""
shopsms_url "https://sklep.sklep-sms.pl"
```