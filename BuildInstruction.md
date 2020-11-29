A NatívKomponens a ServerApplication alatt található, a szerver futtatása előtt, x64 és RELEASE módban kell buildelni a NativeComponent.sln-t.

A backend tesztelésére, használtuk a webalkalmazás /fetch-data oldalát(ez csak url-lel elérhető). megjegyzés hogy a jwt 10 másodperc alatt le jár, szóval újra kell tölteni az oldalt. A tesztelés során lokálisan meg emeltük ezt az időt.