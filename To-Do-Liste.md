# App programmieren mit Andriod Studios
  Charlotte Arens & Antonia Pieper
  12g

<details>
<summary> Inhalt </summary> 

 * [Das Grundgerüst](#Grundgerüst)
 * [Der Code](#Code)
 * [Das Ergebnis](#Ergebnis)
 * [Die Quellen](#Quellen)

</details>  <hr>

<details>
<summary> Grundgerüst </summary> 

* Java Class
  - Main Activity
  - ListArrayAdapter
  - ListItem
* Layout Rescource File
  - activity_main.xml
  - list_item_layout.xml 

 </details>  <hr>

## Vorwort <a name="Vorwort"></a>



## Die App <a name="Vorwort"></a>

Diese Elemente haben wir in unsere App eingebaut:
Checkbox:

![image](https://user-images.githubusercontent.com/54152589/78472184-0a6c5580-7737-11ea-915d-b1b2320c726e.png)
![image](https://user-images.githubusercontent.com/54152589/78472189-10facd00-7737-11ea-9173-58c22675e883.png)

Leiste:

![image](https://user-images.githubusercontent.com/54152589/78472162-f0cb0e00-7736-11ea-843a-084790ba67ed.png)

Items:

![image](https://user-images.githubusercontent.com/54152589/79008604-0b015380-7b5e-11ea-84aa-5f7469a9b4bd.png)
![image](https://user-images.githubusercontent.com/54152589/79008454-be1d7d00-7b5d-11ea-9b87-0e07369df994.png)


Mülleimer/DeleteButton:

![image](https://user-images.githubusercontent.com/54152589/78472146-e14bc500-7736-11ea-9e3c-b65a554b4819.png)

## Das Grundgerüst <a name="Grundgerüst"></a>

 ##### Java Class : 
Die Java Class dient als eine Art Bauplan und definiert die grundlegenden Eigenschaften und Fähigkeiten eines Objektes. Außerdem ist es die oberste Organisationseinheit im Quelltext. So haben wir zum Beispiel eine public class verwendet. Wenn eine Klasse public ist, kann diese auch von anderen Klassen erkannt werden und auf diese zugegriffen werden. Weitere Java Classes sind protected (Zugriff ist nicht aus Klassen des selben Package, wie "default" sondern auch Subklassen erlaubt), Default (Zugriffbarkeit obwohl keine Zugriffsmodifikation festgelegt wurde) und private (nur sichtbar für die Klasse in der sie erstellt wurde).
 ##### Main Activity :

Die "Main Activitiy" beschreibt die Daten und Funktionen hinter dem Startbildschirm der App. In einer App mit mehreren verschiedenen Anzeigen und Seiten gibt es für jede Seite eine "Activity". Da unsere App, die TODO-Liste, nur eine Seite hat, gibt es auch nur eine Activity.
In der "Main Activity" beschreiben wir daher die Funktionen, die unsere App erfüllen muss. Hier definieren wir, welche Objekte angezeigt werden, wenn die App geöffnet wird und beschreiben die Aktionen, welche ausgeführt werden, wenn die Buttons auf der Oberfläche gedrückt werden.

Die Klasse "MainActivitiy" erweitert die Klasse "AppCompatActivity". Dies ist eine Standard-Klasse in Android, die das Grundgerüst einer App bereitstellt. In Java können wir durch Vererbung auf dieser Klasse aufbauen und mit @OverRide von Android definierte Funktionen mit eigener Logik versehen:

onCreate(): Diese Methode ruft das Android Betriebssystem auf, wenn eine App gestartet werden (Wir müssen und daher nicht weiter darum kümmern, dass unsere Logik ausgeführt wird. Das übernimmt alles Android für uns). In der Methode definieren wir die Startzustände unserer App und initialisieren alle später benötigten Objekte. Hierzu gehört auch die Liste, die die Elemente unserer TODO-Aufgaben speichert.

Unsere Klasse definiert darüber hinaus weitere vererbte Methoden, die benötigt werden, um auf Nutzereingaben zu reagieren. Android definiert eine Schnittstelle hierfür. View.OnClickListener und AdapterView.OnItemClickListener definieren dabei Methoden, welche wir definieren:

onClick() aus View.OnClickListener: In dieser Methode definieren wir die Aktionen, welche ausgeführt werden, wenn der Nutzer der App Elemente wie Buttons auf dem Bildschirm antippt. In einer Abfrage suchen wir nach dem angeklickten Element und definieren für diese Aktionen.

onItemCLick() aus AdapterView.OnItemClickListener: Dies ist eine spezielle Methode für unseren Listen-Adapter. Hier definieren wir die Aktionen, die ausgeführt werden sollen, wenn auf ein Objekt unserer TODO-Liste geklickt wird.


 ##### ListArrayAdapter:

Darüber hinaus haben wir herausgefunden, dass Android einen Adapter zur Verfügung stellt, mit dem man in einer Liste eigens definierte Strukturen anzeigen kann. Der Adapter ermöglicht damit eine Steuerung des "ListViews" (https://developer.android.com/reference/android/widget/BaseAdapter). Der Adapter wird in der Klasse "BaseAdapter" von Android definiert. Wir müssen daher diese Klasse nutzen und erweitern, um eine Liste von Einträgen mit CheckBoxen und Texten zu definieren.

Adapter: Um die Daten in einem ListView zu füllen verwenden wir einfach Adapter. Listenelemente werden automatisch in eine Liste eingefügt, wobei ein Adapter verwendet wird, der den Inhalt aus einer Quelle wie einer Arrayliste, einem Array oder einer Datenbank bezieht.

Adapter: Ein Adapter ist eine Brücke zwischen UI-Komponente und Datenquelle, die uns hilft Daten in die UI-Komponente zu füllen. Er hält die Daten und sendet die Daten an den Adapter-View, dann kann der View die Daten aus dem Adapter-View übernehmen und die Daten auf verschiedenen Views wie z.B. als Listen-View, Grid-View, Spinner usw. anzeigen.

In Android werden häufig Adapter verwendet, z.B.:

Array-Adapter
Basis-Adapter

ListView ist eine Unterklasse von AdapterView und kann durch Bindung an einen Adapter gefüllt werden, der die Daten aus einer externen Quelle abruft und eine View erstellt, die jeden Dateneintrag darstellt.

Wann immer man eine Liste von einzelnen Elementen hat, die durch ein Array gesichert ist, kann ein ArrayAdapter verwendet werden. Zum Beispiel eine Liste von Telefonkontakten, Ländern oder Namen.

 ##### ListItem:

Das "ListItem.java" definiert in Java, die zu dem Layout gehörige Datenstruktur einer Aufgabe aus der Liste. In ihr wird der Wert der Checkbox in einem boolschen-Wert (True, False) gespeichert und der Text in einem String hinterlegt.

 ##### Layout Rescource File:

 ##### activity_main.xml:

Das Layout steuert das Erscheinungsbild der App. Java gibt an, dass es das für uns erstellte Layout Android Studio namens activity_main. xml verwendet. Das Layout gibt an, wie die Anwendung aussieht. Wir wollen das Aussehen der App ändern, indem wir den angezeigten Text ändern.

 ##### list_item_layout.xml: 

Die "list_item_layout.xml" beschreibt den Aufbau eines Listenelements der TODO-Liste. In einem relationalem Layout wird beschrieben, dass ein Eintrag aus einer Checkbox und einem Textfeld besteht. Durch das relationale Layout ist es möglich zu definieren, dass eine Checkbox ganz links angezeigt wird und direkt daneben der Text der Aufgabe.
 

 ##### listview: 

Die Liste, der blätterbaren Elemente, kann in Android mit ListView angezeigt werden. Es hilft dabei die Daten in Form einer blätterbaren Liste anzuzeigen. Benutzer können dann jedes beliebige Listenelement durch Anklicken auswählen. ListView ist standardmäßig scrollbar, so dass wir keine Scroll-Ansicht oder etwas anderes zu ListView hinzufügen müssen.

ListView wird häufig in Android-Anwendungen verwendet. Ein sehr häufiges Beispiel für ListView ist z.B ein Telefon-Kontaktbuch, bei dem eine Liste der Kontakte in einer ListView anzeigt wird und wenn man darauf klicken, werden Benutzerinformationen angezeigt.


## Der Code <a name="Code"></a>


```
package com.example.todoliste;

// Hier importieren wir alle Elemente, wie Buttons und Textanzeigen, welche wir verwenden.
// Der Import ermöglicht es Java die Definition aller von uns genutzten Elemente zu finden.
import android.os.Bundle;


import android.view.View;
import android.widget.Adapter;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.CheckBox;
import android.widget.EditText;
import android.widget.ListView;
import android.widget.Toast;

import java.util.ArrayList;
import java.util.List;

import androidx.appcompat.app.AppCompatActivity;

// Wir definieren eine Activity, die auf AppCompatActivity basiert und Methoden von 
// View.OnClickListener und AdapterView.OnItemClickListener definiert
public class MainActivity extends AppCompatActivity implements View.OnClickListener {

    // Definition der Objektinstanzen für die Speicherung der Daten und Anzeige der graphischen Elemente benötigt 
    // werden
    // private, da wir die folgenden Objekte nur innerhalb dieser Klasse verwenden
    private EditText itemET;
    private Button btn;
    private ListView itemsList;
    //private CheckBox checkBox;
    private ArrayList<ListItem> items;
    private ListArrayAdapter adapter;
    //private ArrayAdapter<String> adapter;
    private ItemCallback callbackChecked;
    private ItemCallback deleteCallback;

    // Überschreiben der Methode onCreate(). Android ruft diese Methode auf, wenn die App gestartet wird
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        items = new ArrayList<>();

        // Referenzierung der graphischen Objekte
        itemET = findViewById(R.id.item_edit_text);
        btn = findViewById(R.id.add_btn);
        itemsList = findViewById(R.id.items_list);

  // hier definieren wir erneut eine Art Listener. Die Methode itemClicked führen wir nicht
        // hier aus, sondern in dem ListArrayAdapter. Indem wir unser callbackChecked-Objekt an diesen
        // übergeben, gewähren wir ihm indirekt Zugriff auf die Liste mit den TODOs
            // Wenn wir von dem Adapter eine position eines angehakten Items erhalten, setzen wir
            // auch in unserer Liste an der Position den geänderten Wert, bzw. schalten den Wert um
          
// Hier definieren wir Objekte, die wir an den ListArrayAdapter übergeben, um Benachrichtigungen
        // von der GUI zu ermöglichen.
        // Der Listarray Adapter kann auf den übergebenen Objekten Methoden ausführen,
        // welche wir hier definieren.

        // Objektdefinition für das checken der Boxen unserer Liste
        callbackChecked = new ItemCallback() {
            // Wenn wir von dem Adapter eine position eines angehakten Items erhalten, setzen wir
            // auch in unserer Liste an der Position den geänderten Wert, bzw. schalten den Wert um
            @Override
            public void action(int position) {
                items.get(position).changeChecked();
            }
        };

        // Objektdefinition für das löschen von Elementen
        deleteCallback = new ItemCallback() {
            @Override
            public void action(int position) {
                items.remove(position);
                adapter.notifyDataSetChanged();
            }
        };


        //items = FileHelper.readData ( this);

        adapter = new ListArrayAdapter(getApplicationContext(), items);
       //adapter = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_1, items);
        itemsList.setAdapter(adapter);
 
        // Registrierung von "Listenern". Diese ermöglichen die Benachrichtigung, wenn ein Element geklickt wird.
        // Listener werden benötigt, damit die Methoden onClick() und onItemClick() bei Nutzeraktionen 
        // benachrichtigt werden
        btn.setOnClickListener(this);
        

    }

    // Überschreiben der Methode onClick(). Android ruft diese Methode auf, wenn ein Element auf der Oberfläche 
    // angeklickt wird
    @Override
    public void onClick(View v) {
        // Abfrage welches Element geklickt wurde
        switch(v.getId()) {
            case (R.id.add_btn):
                String itemEntered = itemET.getText().toString();
                if(itemEntered.equals("") || itemEntered == null){
                    Toast.makeText(this, "Empty Task cannot be added", Toast.LENGTH_SHORT).show();
                    break;
                }
                items.add(new ListItem(itemEntered, false));
                itemET.setText("");
                //FileHelper.writeData(items, this);
                adapter.notifyDataSetChanged();
                Toast.makeText(this, "Item Added", Toast.LENGTH_SHORT).show();
                break;
            case (R.id.td_item_checkbox):
                Toast.makeText(this, "Checked", Toast.LENGTH_SHORT).show();
        }
    }

}


```

 ##### ListArrayAdapter:

```
package com.example.todoliste;

// Importieren graphischer Elemente
import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseAdapter;
import android.widget.CheckBox;
import android.widget.CompoundButton;
import android.widget.ImageView;
import android.widget.ListView;
import android.widget.TextView;
// Import einer Datenstruktur
import java.util.ArrayList;

public class ListArrayAdapter extends BaseAdapter {

    // Datenstruktur als Zwischenspeicher für eine TODO-List Element
    static class ViewHolder {
        // public, um den Zugriff auch außerhalb der Klammern zu ermöglichen. Dies ist ein Sonderfall, da wir mit 
        // dem ViewHolder quasi eine neue Klasse definieren. Die Elemente td_item_name und td_checkbox wollen wir 
        // aber in unserem Adapter benutzen und nicht im Viewholder
        public TextView td_item_name;
        public CheckBox td_checkbox;
        public ImageView td_delete_button;
    }

     //private ListView todoList;
    // Objekte, die eine Referenzierung der Elemente der Oberfläche ermöglichen
    // Context der App
    private Context context;
    // Werkzeug zum zusammenführen von ListView und eines eigens definierten Listenelements
    private LayoutInflater inflater;
    // Zwischenspeicher für die Listenelemente
    private ArrayList<ListItem> items;
    private ItemCallback itemCallback;
    private ItemCallback deleteCallback;
    // Konstruktor: Initialiseren des Contextes, des Inflaters und der Listenelemente
    public ListArrayAdapter(Context applicationContext, ArrayList<ListItem> items ItemCallback checkCallback, ItemCallback deleteCallback) {
        this.context = context;
        inflater = (LayoutInflater.from(applicationContext));
        this.items = items;
        this.checkCallback = checkCallback;
        this.deleteCallback = deleteCallback;
    }

    // Methode mit der die MainActivity auf den Listview zugreifen kann
    @Override
    public View getView(final int position, View view, ViewGroup viewGroup) {
        // Erzeugen einer ListView Instanz
        final ViewHolder holder;
        // Prüfung ob schon ein View angelegt wurde, also ob die graphischen Elemente schon referenziert sind
        if (view == null) {
            // Graphische Objekte initialisieren
            view = inflater.inflate(R.layout.list_item_layout, null);
            holder = new ViewHolder();
            holder.td_item_name = (TextView) view.findViewById(R.id.td_item_name);
            holder.td_checkbox = (CheckBox) view.findViewById(R.id.td_item_checkbox);
            // Setzen des Tags zum späteren wiederfinden des richtigen Views.
 holder.td_delete_button = view.findViewById(R.id.td_delete_button);
            view.setTag(holder);
           
        }
        else {
            // Falls grafischen Oberfläche schon erzeugt und referenziert: Werte aus bestehendem View übernehmen
            holder = (ViewHolder) view.getTag();
        }
            // Setzen der Inhalte aus der grafischen Oberfläche auf die übergebenen Werte
            holder.td_item_name.setText(items.get(position).getName());
            holder.td_checkbox.setChecked(items.get(position).isChecked());
            holder.td_checkbox.setTag(position);
holder.td_delete_button.setImageResource(R.drawable.ic_delete_red);

            // Definiton von Listenern, welche von der graphischen Oberfläche automatisch
            // aufgerufen werden.

            // Aufruf des Callback Objekts, die eine Methode in der MainActivity auslöst.
            // Wird ausgeführt, wenn eine Checkbox angehakt wird.
            holder.td_checkbox.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    checkCallback.action(position);

    });
    // Aufruf des Callback Objekts, welcher eine Methode in der MainActivity auslöst.
            // Wird ausgelöst wenn das Mülleimer.Icon angeklickt wird
            holder.td_delete_button.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    deleteCallback.action(position);
                }
            });

        return view;
    }


    // Da wir auf dem BaseAdapter aufbauen, müssen wir definieren, welche Werte in den Standardmethoden übergeben 
    // werden, die der BaseAdapter definiert. Hier gewähren wir Zugriff auf die Daten unserer Liste.
    @Override
    public int getCount() {
        if(items == null){
            return 0;
        }
        return items.size();
    }

    @Override
    public Object getItem(int i) {
        return items.get(i);
    }

    @Override
    public long getItemId(int i) {
        return i;
    }
}


```

 ##### ListItem:

```
package com.example.todoliste;

import java.util.List;

// Einfache Datenstruktur, welche den Inhalt eines ListItems, also eines Elementes aus unserer TODO-Liste 
// beschreibt
public class ListItem {

    // private, da wir die Attribute nur in dieser Klasse benutzen. 
    private String name;
    private boolean checked;

    // Konstruktor der beschreibt, wie man ein neues ListItem anlegen kann. 
    ListItem(String name, boolean checked){
        this.name = name;
        this.checked = checked;
    }

    // Folgend definieren wir Getter- und Setter-Methode, welche von Außerhalb Zugriff auf unsere ListItem- 
    // Attribute ermöglichen
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public boolean isChecked() {
        return checked;
    }

    public void setChecked(boolean checked) {
        this.checked = checked;
    }
    // Prüft welcher Wert gesetzt ist und schaltet auf den jeweils anderen Wert um
    public void changeChecked(){
        if(this.checked = false){
            checked = true;
        }
        else{
            checked = false;
        }
    }
}

```

**##### Layout Rescource File:**


 ##### activity_main.xml:
In der ActivityMain.xml beschreiben wir das Aussehen unserer MainActivity, also unserer Startseite der App. Diese besteht aus einer Eingabezeile für neue Einträge, einem Button zum Hinzufügen dieser und einem Anzeigebereich, in welchem die Einträge der TODO-Liste angezeigt wird. Es wird ein Lineares Layout gewählt, da hiermit die Elemente simpel hintereinander positioniert werden können.

```
<?xml version="1.0" encoding="utf-8"?>

<!-- Lineares Layout "vertikal" um die Liste der Aufgaben unter den Eingabeelementen anzuzeigen. -->

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".MainActivity">


    <!-- Verschachteltes "horizontales" Layout, um die Eingabeelemente weiter zu untergliedern und die 
    Texteingabe und den Hinzufügen-Button nebeneinander darzustellen. -->

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="12dp"
        android:layout_marginBottom="12dp"
        android:orientation="horizontal">

        <EditText
            android:id="@+id/item_edit_text"
            android:inputType="text"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="4"
            android:hint="@string/item_edit_text"
            android:importantForAutofill="no" />

        <Button
            android:id="@+id/add_btn"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="@string/add_btn" />

    </LinearLayout>

        <ListView
            android:id="@+id/items_list"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="12dp"
            android:divider="#ff00ff"
            android:dividerHeight="2dp"
            android:listSelector="#0f0"
            />



 </LinearLayout>

```
 ##### list_item_layout.xml:
In einem Relativen Layout können wie einfach bestimmen, in welchem Verhältnis die Elemente eines ListItems zueinander stehen. Die Checkbox soll ganz links sein und daneben der Text.
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:descendantFocusability="blocksDescendants"
    android:padding="8dp">

    <!-- Der Checkbox geben wir Attribute mit, die besagen, dass dieses Objekt ganz links angeordnet sein soll.
    Dies machen wir mit android:layout_alignParentLeft="true" und android:layout_alignParentStart="true". Die 
    Größe des Elements soll den Inhalt vollumfänglich darstellen, daher "wrap_content". -->

    <CheckBox
        android:id="@+id/td_item_checkbox"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true"
        />

    <!-- Den Text View positionieren wir mit android:layout_toEndOf="@id/td_item_checkbox"
    android:layout_toRightOf="@+id/td_item_checkbox" direkt rechts neben die Checkbox. Auch hier
    soll das GUI Element genauso breit sein und hoch sein wie der Text Platz einnimmt, daher "wrap_content" -->

    <TextView
        android:id="@+id/td_item_name"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="24sp"
        android:layout_toEndOf="@id/td_item_checkbox"
        android:layout_toRightOf="@+id/td_item_checkbox"
        />

   <ImageView
        android:id="@+id/td_delete_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:padding="10dip"
        android:layout_centerVertical="true"
        android:layout_alignParentRight="true"
        android:layout_alignParentEnd="true" />

</RelativeLayout>

```

---
## Android Emulator:

Den Android Emulator haben wir genutzt, um unsere App auszuprobieren und um unseren Fortschritt zu überprüfen. 

### Entwicklung <a name="Entwicklung"></a>

---

![image](https://user-images.githubusercontent.com/54152589/72661698-b8405180-39dd-11ea-9c7b-708e3fadcc3f.png)

---

![image](https://user-images.githubusercontent.com/54152589/74823571-335f9500-5307-11ea-9103-a11706740e56.png)

---

![image](https://user-images.githubusercontent.com/54152589/77313560-64672700-6d04-11ea-8800-eefdb9543a6b.png)

---

![image](https://user-images.githubusercontent.com/54152589/78458665-7016fe00-76b3-11ea-9b33-4ac40590d54b.png)

---

## Das Ergebnis <a name="Ergebnis"></a>

---

![image](https://user-images.githubusercontent.com/54152589/78458665-7016fe00-76b3-11ea-9b33-4ac40590d54b.png)

---

![image](https://user-images.githubusercontent.com/54152589/78471991-c167d180-7735-11ea-88fd-65ad5aead8f1.png)

---

## Die Quellen <a name="Quellen"></a>

* https://developer.android.com/reference/android/R.drawable
* https://developer.android.com/reference/android/widget/BaseAdapter
* https://www.tippscom.de/wie-du-eine-to-do-listen-app-in-android-programmierst-teil-1/
* https://samderlust.com/dev-blog/mobile-development/create-a-simple-todo-app-in-android
* https://de.wikibooks.org/wiki/Java_Standard:_Klassen#private

