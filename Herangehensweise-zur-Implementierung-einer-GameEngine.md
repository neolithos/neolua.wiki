## Frage

Welches wäre deiner Meinung nach der beste Weg, NeoLua für das Skripten von NPC einzusetzen.

## Problem

NPC oder allgemein Objekte in Spielen werden immer wieder erzeugt und zerstört. Das eventuell zugehörige Script immer wieder neu zu kompilieren kann zu Performanceengpässen führen.
Dies ist auch nicht notwendig, da sich die Objekte in Klassen einteilen lassen und jede Klasse ihr eigenes Set an Scripten erhält.

## Lösung

Jedes Script erhält für die gescripten Anteil eine LuaTable, die die Entsprechenden funktionen enthält. 

```Lua
local npc = {}

function npc:Hit(obj)
end;

return npc;
```

Die Funktionen können per CallMember oder dynamic calls einfach aufgerufen werden.

```C#
public class NPC
{
  public NPC(LuaGlobal env) // P1
  {
    Ability = env.DoChunk(scriptfile); // P2
  }

  public void Hit(object obj) // P3
  {
    Ability.Hit(obj);
  }

  public dynamic Ability { get; private set; }
}
```
Was ist Problematisch bei diesem Ansatz.
* P1: Da alle Scripte innerhalb des globalen Environments kompiliert werden, kann es zu Problemen mit Globalen funktionen kommen und unvorhergesehenen verhalten.
* P2: Jedesmal wenn ein NPC erzeugt wird, wird immer wieder das Script erneut übersetzt. Das ist Zeit.
* P3: Das Mischen von Host- und Scriptcode bewirkt, dass Proxycode geschrieben werden. Das blählt das System auf.
