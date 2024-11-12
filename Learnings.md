# Enums
## Wie
```Java
public enum Suit{  
    CLUBS(1,"Kreuz"), //Kreuz  
    SPADES(2,"Pik"), //Pik  
    HEARTS(3,"Herz"), //Herz  
    DIAMONDS(4,"Karo"); //Karo  
  
    public final String gName;  
    public final int value;  
    Suit(int value, String gName) {  
        this.value = value;  
        this.gName = gName;  
    }
}

////////////////////////////////
// ausgeben z.b. mit
Suit.CLUBS.value;
Suit.CLUBS.gname;
```
## Was
- Enums werden immer in Caps geschrieben
- Enums sind immer final (Konstanten)
- Es können attribute hinzugefügt werden mithilfe des Konstruktors