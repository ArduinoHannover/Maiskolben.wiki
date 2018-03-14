Für den Maiskolben ist eine Erweiterung um eine Abschaltvorrichtung möglich (**Version 3.0/3.1**). Der LiPo ist im Normalfall getrennt und wird erst durch Gedrückthalten der Power-Taste aktiviert. So kann der Akku dauerhaft verbunden bleiben (sollte bei längerer Nichtbenutzung aber getrennt werden). Zusammen mit dem Maiskolben Charger kann somit eine komplett mobile Lötstation gebaut werden.

Material:

* 2x Schottky Diode SOD323 (etwa S4)
* 1x NPN Transistor SOT23 (etwa 2SC945)
* 2x 10k Widerstand 0805

NO_SW1 und NO_SW2 müssen zunächst getrennt werden (kleine Leiterbahn verbindet den Lötjumper).

Sofern R13 bestückt ist, muss dieser entfernt werden, kann jedoch wiederverwendet werden, denn R31 und R34 müssen mit einem 10k Widerstand bestückt werden.

Q3 ist die Stelle, an der der Transistor eingelötet werden muss.

D8 für die Schottky liegt direkt neben dem Transistor, Durchflussrichtung in die Mitte der Platine. Entgegen des Bestückungsdrucks und der Pads muss auch Q5 unter der LED mit einer Schottky bestückt werden, entgegengesetzt zu D8 (also ebenfalls in die Mitte zeigend). Das untere Bein von Q5 bleibt frei.


Damit die Abschaltvorrichtung funktioniert, muss noch eine aktuelle Software-Version aufgespielt werden, allerdings sollte die auf den Revisionen 3.1 aktuell genug sein.