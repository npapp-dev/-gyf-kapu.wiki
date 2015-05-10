A cél egy agrárgazdasági szolgáltató cég vállalatirányítási rendszerének (ERP), és a rá épülő ügyfélkapujának a megvalósítása.

Az ügyfélkapun keresztül az ügyfél online leadhat igényléseket, amiknek a sablonjait egy intelligens űrlap összeállító modulban állíthatját össze adminisztrátorok.

Az ügyfélkapuhoz adminisztrátor adhat hozzáférést ügyfeleknek, akik már az ERP rendszerben szerepelnek. Az ügyfélkapuba ügyfélazonosító és jelszó megadásával lehet belépni, amit emailben küld ki a rendszer, generált jelszóval. Bejelentkezés után az felhasználó a jelszavát módosíthatja.

Az feladott igényléseket az ERP rendszerből el kell tudni érni, és tudni kell hozzá eredményt rögzíteni, amit az ügyfél az ügyfélkapun láthat. Az igénylések feladásáról a rendszernek küldenie kell értesítő emailt az ügyintézőknek, továbbá az igénylés állapotváltozásairól az ügyfélnek.

Az igényléseket tudni kell pdf formátumban nyomtatni.



ERP:

Felhasználók: Admin, Dolgozó, Telephely vezető

Ügyfelek: név cím, telefon, ügyfél azonosító

Számlázás: számla sorszámozás, tételek, kifizetések, pdf nyomtatás

Pénztár kezelés: pénztárak (telephelyenként egy), pénztár tételek, stornózás, hozzárendelt felhasználók, számla kifizetés alapján auto pénztár tétel, pdf nyomtatás

API: ügyfelek a ügyfélkapu felé.


Ügyfélkapu:

Felhasználók: Admin, Ügyfél

Igénylések: űrlapok, ügyfél kiválasztás erpből, kivitelezési terv, email értesítés, nyomtatás

API: igénylések az ERP felé