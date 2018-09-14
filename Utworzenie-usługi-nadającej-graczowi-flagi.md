1.  Potrzebujemy plików:
    * scripting/shopsms_service_vip.sp
    * scripting/include/shopsms.inc
    * scripting/include/shopsms_const.inc
2.  Pliki `shopsms.inc` oraz `shopsms_const.inc` wrzucamy do folderu `scripting/include/` ( radzę poczytać o: [Kompilacji Lokalnej](http://amxx.pl/topic/9778-kompilacja-lokalna/) )
3.  Otwieramy plik `shopsms_service_vip.sp` i edytujemy następujące linijki:
    ```
    6: #define SERVICE_ID "govip"
    12: name = "Shop SMS: Service: VIP"
    14: description = "ShopSMS's sxtension that allow players to purchase VIP."
    ```
    **SERVICE_ID ""** - unikalne id usługi  
    **name = ""** - nazwa pluginu  
    **description = ""** - opis pluginu

4.  Kompilujemy.

5.  Wgrywamy plik na serwer do folderu `plugins`

6.  Wchodzimy do Panelu Admina na stronie WWW, przechodzimy do zakładki `Usługi` i klikamy przycisk `Dodaj Usługę`

    ID - podajemy to samo id co w pluginie  
    Nazwa - nazwa usługi  
    Krótki opis - opis usługi, który będzie się wyświetlał na serwerze _( max: 28 znaków )_  
    Opis - skrótowy opis usługi, który będzie się wyświetlał na stronie WWW _( Nie jest to pełny opis! Ten wprowadzamy w pliku *.html )_  
    Tag - wpisujemy "_dni_"  
    Kolejność - podajemy liczbe, która oznacza kolejność wyświetlania na liście usług  
    Metoda - wybieramy opcję "Dodatkowe Uprawnienia / Flagi"  
    WEB - wybieramy, czy usługa będzie widoczna na stronie WWW  
    Typy - wybieramy na co będzie można wykupić usługę  
    Flagi - flagi jakie otrzyma gracz po zakupieniu usługi  

7.  Należy pamiętać, aby przejść także do zakładki 'Serwery' i uruchomić daną usługę na odpowiednich serwerach.