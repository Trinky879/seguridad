# Defensa · Variante 4
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: se pusieron en rojo el A2 y el A7 solamente
- Qué miré para encontrarla (orden y lo que vi): El enunciado es diferente y tenia que cambiar el masquerade y quitarlo
- Qué estaba mal y por qué rompía esas pruebas: pues al decirme que tengo que quitarlo tengo que hacer lo que me pide el enunciado porque colapsa lo que tenia hecho de la practica original con la averia nueva
- Cómo lo arreglé: cambiado el codigo del A7 quitando el masquerade
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala): he cambiado esta regla: iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport 22 accept y la he cambiado por 	iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport {443, 22} accept comment "Defensa"

- En qué tabla y cadena, y por qué ahí: porque haya mas de un puerto ponemos los {} con el 443 y el 22 para que puedan acceder ambos puertos
- Lo que sale en la comprobación: Tienda online de bodegas antlantico
- Pruebas del comprobador que cambian, y por qué: Al principio ejecutamos en el ./lab.sh enologa este comando: curl -s --max-time 3 http://172.16.20.10:443 y no nos sale nada, pero una vez que tengamos hecho la regla corectamente nos saldra la pagina de tienda online de bodegas atlantico sin cifrar