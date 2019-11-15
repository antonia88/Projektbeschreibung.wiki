# Bedienungsanleitung - Programmierung eines eigenen Alexa Skills 
## Cafeteriaspeiseplan und Kalender Skill
  Charlotte Arens & Antonia Pieper
  12g

* [Vorwort](#Vorwort)
* [Durchführung](#Durchführung)
   * [Allgemein](#0.)
   * [1.](#1.)
   * [2.](#2.)
   * [3.](#3.)
* [Ablesen des Speiseplans](#Ablesen)
* [Herausforderungen](#Herausforderungen)
* [Ergebnis](#Ergebnis)

## Vorwort
Als wir uns überlegen sollten, an was für einem Projekt wir dieses Halbjahr in Informatik arbeiten wollten, hatten wir sofort die Idee einer Spracherkennung. Im Alltag werden Sprachassistenssysteme immer populärer. Sie sind in fast jedem elektronischen Gerät verbaut, wie dem Handy, dem Computer sogar im Auto finden wir Sprachassistenten. Uns beiden war der Umgang mit diesen Systemen geläufig, aber wir wussten beide nicht wie so etwas funktioniert oder ob wir sogar eine Funktion selber erstellen können. Studien zu Folge nutzen rund 15% der Deutschen mit Internetzugang bereits Sprachlautsprecher mit digitalen Sprachassistenten, wie z.B. Amazon Echo, Google Home und Apple HomePod. 32% der Bürger haben generelles Interesse an solchen Systemen. (Quelle: https://www.destinet.de/) 
Da wir beide nicht sehr viel Erfahrung mit dem Programmieren von Spracherkennung hatten, hatten wir auch nur begrenzt Vorstellungen über die Realisierbarkeit. Aus diesem Grund haben wir zunächst recherchiert. In unseren Recherchen sind wir auf mehrere Möglichkeiten gestoßen eine Spracherkennung zu bauen und zu programmieren. Wir haben uns letztendlich dafür entschieden, das von Amazon bereitgestellten Alexa Skill Kit zu nutzen, um eine Spracherkennung zu bauen. Genau genommen bauen wir keine Spracherkennung, sondern wir nutzen die von Amazon bereitgestellte Spracherkennung und programmieren dazu unseren eigenen Alexa Skill. Wir nutzen Alexa, aber bauen uns unsere eigene Funktion. Alexa weiß zwar bereits, wie das Wetter ist und wo die Stadt Riga liegt, aber wir wollen etwas programmieren, was Alexa nicht wissen kann wie zum Beispiel den Speiseplan der Cafeteria der Stormarnschule oder unsere Klausurtermine bzw. unsere Ferienzeiten.

***
 ![image](https://user-images.githubusercontent.com/54152589/66549999-c7914280-eb44-11e9-8cff-d657cd61c035.png)
***


## Durchführung
### Allgemein<a name="0."></a>
Um eine eigene Spracherkennung mithilfe eines Alexa Skill Kit zu programmieren, benötigt man zunächst einen Amazon Developer Account. Auf diesem Account kann man auf der eigenen Amazon Developer Console zu dem Alexa Skill Kit gelangen, um dort einen **neuen Skill zu entwickeln**. 
***
![image](https://user-images.githubusercontent.com/54152589/66551132-25268e80-eb47-11e9-8282-2829dd8db59a.png)
***
Wenn man einen neuen Skill entwickelt, muss man dem Skill zunächst einen **Namen geben** und die **Region/Land** auswählen aus der man programmiert. Danach kann man das Skill Modell ausgesucht, welches die Grundlage für den eigenen Skill wird.
Es gibt **vier unterschiedliche Skill Typen/Modelle**, die man nutzen kann.  Der Unterschied zwischen den vier Modellen ist die Funktion und die Aufgabe, die sie am Ende ausführen sollen. Das Alexa Skills Kit bietet einerseits sogenannte pre-built Modelle, wie der Smart Home Skill, der Flash Briefing Skill und der Video Skill. Bei diesen vorgefertigten Modellen sind Fragen vordefiniert. Der Smart Home Skill zum Beispiel wird genutzt um eigenen Smart Home Geräten (Kameras, Leuchten,Smart TVs) zu steuern. Bei diesen Smart Home Skills sind Anfragen wie "Alexa, schalte die Wohnzimmerbeleuchtung ein" schon integriert. Wir haben uns für den Custom Skill entschieden, da dort nur das Grundgerüst gegeben ist und man am freiesten mit dem Skill arbeiten kann.
***
![image](https://user-images.githubusercontent.com/54152589/66553330-2fe32280-eb4b-11e9-8d38-a4b53263f510.png)
***
Neben der Auswahl eines Skill Modells muss auch der **Endpoint** verwaltet werden.
Ein Endpoint ist ein Kommunikationsendpunkt/ Kommunikationsnetzknoten. Es ist eine Schnittstelle, die von einer kommunizierenden Partei oder von einem Kommunikationskanal offen gelegt wird. Amazon stellt für die Kommunikation mit Alexa für Java und Node.JS Frameworks zur Verfügung. Möchte man also ein eigenes Backend (Def.: Begriff aus der Informationstechnik, welcher die Datenverarbeitung und- speicherung im Hintergrund von Software, Apps, Webseiten und mehr umfasst) hosten, ist ein Trusted-Zertifikat notwendig (Quelle: https://entwickler.de/online/iot/alexa-skill-579756370.html). 

Als Endpoint/Host-Programmierung haben wir uns entschieden eine von Alexa bereitgestellten Webservices (AWS) benutzt.

Das Alexa Skill Kit gehört zu einen der öffentlichen Webservices von Amazon. Ein weiterer Webservice von Amazon ist der AWS Webservice, der unter AWS Lambda Funktion als Endpoint bereitgestellt werden kann. Der Endpoint wird am Ende wichtig werden, wenn man den Skill ferig gebaut hat, diesem Antworten vorgeben möchte und als Spracherkennung testen möchte.
***
![image](https://user-images.githubusercontent.com/54152589/66553423-61f48480-eb4b-11e9-98e3-850e93be51e6.png)
***
Das **Bauen** eines eigenen Skills mithilfe des Alexa Skill Kits:
***
![image](https://user-images.githubusercontent.com/54152589/66555037-4b036180-eb4e-11e9-9a1b-a51f4b61f354.png)
***
Es braucht nur **vier Schritte** zum Erstellen eines Alexa Skills. Zuerst wird der Aufrufname (Invocation Name) festgelegt. Den Namen kann man sich selbst aussuchen (muss aber zwei Wörter lang sein) und wird später genutzt zum Aufrufen unseres Skills. So wie z.B **Alexa**, sag mir...
Unser Aufrufname heißt **cafe speise**, was gibt es morgen ...
Unser Kalender Skill wird genau so wie der Speiseplan Skill erstellt. Nur wird er mit **schul kalender** aufgerufen und und wir geben natürlich andere Fragen vor. Erst an der AWS Lambda Schnittstelle wird es Unterschiede geben. 
***
![image](https://user-images.githubusercontent.com/54152589/66555638-4be8c300-eb4f-11e9-8fe7-552670399a4b.png)
***
Als Nächstes muss man Intents erstellen. Ein **Intent** ist eine **Absicht** und stellt eine Aktion dar, die die gesprochene Anforderung eines Benutzers erfüllt. Unser Intent soll die Frage beantworten, was es zum Essen in der Cafeteria gibt. Daher geben wir dem Intent den namen Cafespeise bzw. Klausuren und Ferien, da unser zweiter Skill die Klausurentermine und die Ferienzeiten kennen soll.
***
![image](https://user-images.githubusercontent.com/54152589/66556253-2c9e6580-eb50-11e9-93b3-581717ca75f0.png)
***
Anschließend müssen mögliche **Fragen formuliert** werden, die der Benutzer stellen könnte. Dabei müssen aber alle Fragen synonyme für die eigentliche Frage sein, die später beantwortet werden soll. Intents können optional Argumente haben, die als Slots bezeichnet werden. Slots könnten bei unserem Beispiel zum Beispiel die Wochentage sein oder die Uhrzeit. Diese Slot-Funktion haben wir in unserem Kalender Skill benutzt. Die Beispielaussagen sind eine Reihe von wahrscheinlich gesprochenen Phrasen, die den Absichten zugeordnet sind.
***
![image](https://user-images.githubusercontent.com/54152589/66556390-6b342000-eb50-11e9-9bd9-6e7b6f10bb1b.png)
***
Nachdem der Invocation Name und die Intents erstellt worden sind, kann man zum dritten Schritt kommen und das **Modell bauen** lassen. Dies kann einige Minuten dauern.
***
![image](https://user-images.githubusercontent.com/54152589/66556623-e564a480-eb50-11e9-9104-e5bd0a816565.png)
***

Man kann jederzeit auf die **Hauptkonsole** zurückgreifen, um die Fortschritte zu beobachten. Es wird automatisch grün abgehakt, wenn man einen Schritt fertig gestellt hat.
***
![image](https://user-images.githubusercontent.com/54152589/66556680-fe6d5580-eb50-11e9-917b-8cd099c8952a.png)
***
Der **Jason Editor** zeigt die vorherigen gemachten Schritte in Form von Code wieder.  Wir haben selber einige Veränderungen im Jason Editor vorgenommen um zu testen, ob es einen Unterschied zu den Angaben in der Developer Console macht. Die Developer Console verändert nur unsere Intents etc. direkt in einen Code. Wenn man diese im Code direkt angibt, muss man nur auf Dinge wie Klammern achtet. Später wird aber die Arbeit in einem Quellcode wichtiger.
***
![image](https://user-images.githubusercontent.com/54152589/66560564-f95fd480-eb57-11e9-9b04-2f4332ccf764.png)
***
Zum Schluss muss nur noch der Endpoint verwaltet werden. Endpunkte sorgen für eine kontrollierte Kopplung zweier Systeme. In einen Endpunkt stellt ein System in einem Netzwerk (z.B Internet) seine Dienste zur Verfügung. Mithilfe von verschiedenen Videos auf Youtube haben wir einen Weg gefunden mithilfe von AWS Lambda Funktionen einen Endpoint zu erstellen. Als erstes muss man einen **AWS Account erstellen**. (https://www.youtube.com/watch?v=BB3wwxgqPOU)
***
![image](https://user-images.githubusercontent.com/54152589/66559713-21e6cf00-eb56-11e9-8f1a-3ab24e237808.png)
***
Anschließend loggen wir uns ein und **suchen den Lambda AWS Webservice aus** von wo wir eine Funktion erstellen können.
***
![image](https://user-images.githubusercontent.com/54152589/66559899-86a22980-eb56-11e9-8a63-9500cf2074bf.png)
***
Als Nächstes erstellen wir uns eine neue Funktion.
***
![image](https://user-images.githubusercontent.com/54152589/66559961-a9344280-eb56-11e9-9c04-c838157a7f0c.png)
***
Man kann aus unterschiedlichen **Funktionen wählen** .  Wir haben uns die Amazon Infrastruktur für das Hosten unseres Skills genutzt, um nicht selbst einen Server mit NodeJS (Node Java Script) einrichten zu müssen, sowie Endpunkte zu konfigurieren. NodeJs ist eine Laufzeitumgebung für JavaScript.(Der serverlose Webservice ist für uns am besten, da wir zum einen ****keinen Server**** haben und zum anderen da es eine serverlose Alexa Skill Kit Funktion gibt.)Es bestand die Möglichkeit einen Blueprint zu nehmen, aber es gab leider keinen Alexa Skill Kit Blueprint, wie wir es in einem Turorial  gesehen haben. Zuletzt gäbe es noch Funktionen ohne Vorgabe, aber diese müsste man von Anfang an selber programmieren und einrichten.
***
![image](https://user-images.githubusercontent.com/54152589/66560060-e567a300-eb56-11e9-8cfc-c1c3f7cc99ff.png)
***
Nachdem wir die Funktion ausgewählt haben, haben wir der Funktion noch unseren Projektnamen zugeteilt und danach bereitgestellt (**deployed**). Das Bereitstellen hat einige Minuten dauern.
***
![image](https://user-images.githubusercontent.com/54152589/66560160-147e1480-eb57-11e9-9c61-5c47ba07a23a.png)
***
![image](https://user-images.githubusercontent.com/54152589/66560356-89e9e500-eb57-11e9-8d41-55e6f75e0ed4.png)
***
In dem Screenshot kann man die **Funktion des Endpoints**  erkennen. Man sieht das Alexa Skill Kit von der wir den Skill gebaut haben und man sieht die Schnittstelle zwischen dem Alexa Skill Kit und dem Alexa Cloud Watch. Die serverlose Lambda Funktion fungiert als Übersetzer zwischen dem ALexa Skill Kit und dem Alexa Server. 

***
![image](https://user-images.githubusercontent.com/54152589/66560492-cc132680-eb57-11e9-8dd7-64dd15f5a7b4.png)
***
Danach müssen nur noch 3 Schritte durchgeführt werden:
1. der Code des Jason Editors wird in die AWS Funktion eingesetzt, nachdem er durch die Webseite https://s3.amazonaws.com/webappvui/skillcode/v2/index.html# übersetzt wurde
2. die Quaifikations ID wird in AWS eingesetzt (somit kennt AWS die Alexa Skill Kit Console)
3. der AWS Link wird als Endpoint in die Developer Console eingesetzt (somit kennt die Alexa Skill Kit Console die Funktion AWS)



### **1.**<a name="1."></a>

Nachdem die Funktion bereitgestellt wurde, ist der Code der Funktion sichtbar. Der initiierte **Funktionscode** bietet ein Gerüst in welchem man seinen Skill aufbauen kann. Wir brauchen diesen Code aber nicht und ersetzen den Funktionscode der serverlosen Funktion. 
Stattdessen **löschen** wir den **Funktionscode** unserer AWS Lambda Funktion und ersetzen den Code mit dem Code aus dem Jason Editor aus der Amazon Developer Console.
***
![image](https://user-images.githubusercontent.com/54152589/66560535-e2b97d80-eb57-11e9-8081-c6ffedd393c6.png) 
***
Wir gehen zurück in den Alexa Skill Kit und **kopieren** den Code des **Jason Editors**.
***
![image](https://user-images.githubusercontent.com/54152589/66563169-7ccff480-eb5d-11e9-8559-893261e94746.png) 
***
Der kopierte Jason Editor Code wird in Lambda verständliche Sprache, auf der Webseite **s3 amazon aws eingesetzt** und übersetzt. (https://s3.amazonaws.com/webappvui/skillcode/v2/index.html)
Dabei ist es wichtig die richtige Webseite zu nehmen ansonsten funktioniert es am Ende nicht richtig. Zuerst haben wir die Webseite skillinator genommen, die aber den Code aus dem Jason Editor nicht richtig übersetzt hat.
(https://skillinator.io/)
Die Webseite s3 amazon aws wird außerdem von Amazon bereitgestellt. Der Jason Code wird in Lambda verständliche Sprache also in NodeJS (Node Java Script) übersetzt. Der NodeJS Code wird anschließend kopiert und in die AWS Lambda Funktion eingesetzt.
***
![image](https://user-images.githubusercontent.com/54152589/66563224-9ec97700-eb5d-11e9-8eb9-c6c879215fa2.png) 
***
Der übersetzte/generierte Code wird nun **in** die serverlose AWS Lambda **Funktion**, also in den leeren Funktionscode **eingefügt.**



### **2.**<a name="2."></a>
Damit die AWS Funktion und die Alexa Skill Kit Console miteinander kommunizieren können muss die **Qualifikations ID** der Alexa Skill Kit Console in die AWS Funktion eingefügt werden.  

Die Qualifikations ID findet man unter Bereich des Endpoints in der Alexa Developer Console.
***
![image](https://user-images.githubusercontent.com/54152589/66564350-15677400-eb60-11e9-8ba6-e97226498442.png) 
***
Nachdem die Qualifikations ID und der Funktionscode eingesetzt wurde kann die Funktion gespeichert werden. 



### **3.**<a name="3."></a>

Danach hat die Funktion ein Link oben rechts in der Ecke entwickelt. Diesen **Link** musste nur noch **kopiert** und als Endpoint in die Alexa Skill Kit Developer Console eingesetzt werden. Dieser "Link" fungiert als Pfadweg, mit der die Verknüpfung der Developer Console und der AWS Funktion gewährleistet wird.
Wenn der kopierte Link von der AWS Funktion als Endpoint in den Alexa Skill Kit Console eingesetzt wurde, kann der Endpoint gesaved (gespeichert) werden und das Modell neu bearbeiten und auf den neusten Stand gebracht werden.
Link kopieren.

Der Endpoint wird in der Alexa Skill Kit Console einsetzen und als **Endpoint gespeichert**.
***
![image](https://user-images.githubusercontent.com/54152589/67042108-76c2b080-f127-11e9-8afb-ecf93dcb86ed.png) 
***
![image](https://user-images.githubusercontent.com/54152589/67042196-a83b7c00-f127-11e9-851a-805864f899d7.png) 
***

Zuletzt kann das **Model** neu **geladen** und gebaut werden.
***
![image](https://user-images.githubusercontent.com/54152589/66564647-c968ff00-eb60-11e9-87b0-f5faead25a6c.png) 
***
Auf der Hauptkonsole kann man sehen, dass alle vier Schritte beendet und abgehakt sind.
***
![image](https://user-images.githubusercontent.com/54152589/66563770-ccfb8680-eb5e-11e9-90d4-28218cb052c0.png) 
***
Als Nächstes kann das Modell unter **Test** ausprobiert werden. Dabei wird der Invocation Name (Aufrufname) eingetragen (oder ausgesprochen wenn Mikrofon vorhanden). Wenn alles richtig gemacht wurde, gibt es eine kurze Antwort und der Programmiercode wird angezeigt. In dem Code können weitere Veränderungen vorgenommen werden, wie z.B die Fragen und Antworten.
***
![image](https://user-images.githubusercontent.com/54152589/66565905-e94df200-eb63-11e9-914a-9e0f133a822c.png)
***

### Arbeit mit dem Code & der Invocation Name

Der Aufrufname hat uns länger beschäftigt und wir fanden ihn sehr interessant, also haben wir uns mit dem Invocation Code auseinander gesetzt.

Als Erstes taucht der Invocation Name nach der Generation des Jason Editor in die Lambda Funktion auf. Die Webseite erkennt beim Übersetzen des Codes den Invocation Name und die Anzahl der Intents.
***
![image](https://user-images.githubusercontent.com/54152589/66566028-38942280-eb64-11e9-8c02-fb8cf4e8c45b.png)
***
Der übersetzte und eingesetzte Code in die AWS Funktion hat den Invocation Name auch im Code (Hier am Beispiel des Cafeteria Skills).
```
cafe speise
``` 
***
![image](https://user-images.githubusercontent.com/54152589/66566089-5d889580-eb64-11e9-8bf1-3f31c0e2d86e.png)
***
Wenn man im Code weiter runter geht, sieht man auch die Antwort auf den Invocation Name. Dies ist auch im nächsten Bild zu erkennen.
***
![image](https://user-images.githubusercontent.com/54152589/66566144-814bdb80-eb64-11e9-9ad0-3cfbef709bf9.png)
***
![image](https://user-images.githubusercontent.com/54152589/66566201-9cb6e680-eb64-11e9-8635-992bbfaead2a.png) 
***

Im Folgenden haben wir im Code die Antworten auf unseren gestellten Fragen ausgebessert und ein bisschen komplexer gemacht, damit am Ende ein Gespräch zwischen dem Nutzer und dem Skill entstehen kann. 

Bei unserem Kalender Skill mussten wir nun im Code die verschiedenen Antworten vorgeben. Dazu gehören Sätze wie: "Wie kann ich behilflich sein? Sag Hilfe um mehr zu erfahren", aber auch die Ferienzeiten und die Klausurtermine. Bei den schon vorgegebenen Intents, wie der Help Intent sind Antwortfelder freigelassen worden, bzw. es war eine Standardantwort vorgegeben. Um den Skill zu personalisieren haben wir diese dann umgeändert. Bei den Ferien- und Klausurterminen wollten wir, dass Alexa auf jeden Slot, den wir zuvor in der Alexa Developer Console definiert haben, eine spezifische Antwort 
hat. Der Ausgangscode sah ungefähr so aus:
```
if (slotValues.Jahreszeit.heardAs) {
            slotStatus +=' ... ' + slotValues.Jahreszeit.heardAs + '...';
        } else {
            slotStatus += '';
        }
```
Um jeden Ferien aber ein eigenes Datum zuzuweisen mussten wir den Code oben vervielfachen und die slotvalues definieren. 
```
if (slotValues.Jahreszeit.heardAs === 'herbst') {
            slotStatus +=' Die ' + slotValues.Jahreszeit.heardAs + ' Ferien sind vom 5. Oktober bis zum 18. Oktober.';
        } else {
            slotStatus += '';
        }
```
So weiß Alexa, wenn sie z.B. herbst versteht, dass sie diese Antwort geben muss. Da wir nur eine spezielle Antwort auf die Frage, wann die Herbst Ferien sind brauchen ist das else undefiniert und einfach leer.

Bei dem Skill Cafe Speise war dann aber die Herausforderung, dass wir nicht die Antworten auf unsere gestellten Fragen selber geben, sondern, dass wir den Speiseplan von der Stormarnschule Webseite ablesen wollen.
***
![image](https://user-images.githubusercontent.com/54152589/67042474-40396580-f128-11e9-8c4a-feb41e37e784.png)
***
![image](https://user-images.githubusercontent.com/54152589/67117128-2eb49400-f1e2-11e9-915f-4be9d9b7b5ad.png)
***
```
  handle(handlerInput) {
        const responseBuilder = handlerInput.responseBuilder;

        let say = 'Willkomen zu deinem Stundenplan. ' + ' Wie kann ich behilflich sein? ' + invocationName + ' ! Sag Hilfe um mehr zu erfahren';

        let skillTitle = capitalize(invocationName);


        return responseBuilder
            .speak(say)
            .reprompt('try again, ' + say)
            .withStandardCard('Welcome!', 
              'Hello!\nThis is a card for your skill, ' + skillTitle,
               welcomeCardImg.smallImageUrl, welcomeCardImg.largeImageUrl)
            .getResponse();
    },
    
```
Zusammengefasst haben wir jetzt einen Skill bei Amazon Alexa mithilfe des Alexa Skill Kit gebaut. Als Endpoint/Host-Programmierung haben wir wiederum eine von Alexa bereitgestellten Webservices (AWS) benutzt. In der Developer Console können wir diesen SkillNachdem wir unseren Skill in der Console unter Test getestet haben, haben wir weitere Funktionen erstellt um unterschiedliche Funktionen auszuprobieren. 
***
![image](https://user-images.githubusercontent.com/54152589/68012889-a9be8580-fc8b-11e9-8570-27961106afd9.png)
***

# Ablesen des Speiseplans von der Stormarnschule-Webseite<a name="Ablesen"></a>

In diesem Abschnitt soll es noch einmal um den Skill gehen, der sich mit der Frage:"Was gibt es am (Tag) zu essen in der Cafeteria?" beschäftigt.
Für unseren Speiseplan Skill definieren wir den (Tag) unter den Slots als Montag, Dienstag, Mittwoch, Donnerstag, Freitag, Samstag und Sonntag. Jetzt können wir nicht nur die Frage stellen was gibt es morgen zu essen, sondern wir können es auf jeden Tag definieren.
Da sich der Cafeteria Speiseplan jedoch jede Woche aktualisiert, hatten wir die Idee den Speiseplan von der (https://www.stormarnschule.de/aktuelles/speiseplan/) Stormarnschule-Webseite ablesen zu lassen. Somit ist der Speiseplan immer aktuell. Zuvor haben wir die NodeJs Console auf AWS (Amazon Webservices) genutzt, um Veränderungen am Code vorzunehmen. Von dort konnten wir die Antworten definieren zu der Frage,  was gibt es morgen zu essen?". 

***
![image](https://user-images.githubusercontent.com/54152589/68013273-c3140180-fc8c-11e9-811b-8bf1ab05ff1f.png)
***

 All diese Antworten haben wir im Code (AWS Lambda Funktion NodeJS Console unter index.js) programmiert.
***
![image](https://user-images.githubusercontent.com/54152589/68399778-36c77a00-0177-11ea-8f06-8d2a48a47bee.png)
***
 Wir wollen jetzt aber, dass eine Funktion die Stormarnschule Webseite nach dem Speiseplan fragt und uns so dann die Frage beantwortet.
***
![image](https://user-images.githubusercontent.com/54152589/68016694-610bca00-fc95-11e9-98be-f4ef8c346959.png)
***
![image](https://user-images.githubusercontent.com/54152589/68016735-754fc700-fc95-11e9-8e2c-56b8aa39bc07.png)
***

Als Nächstes haben wir eine eigene Funktion gebaut, die auf den Server zugreift, auf dem die Stormarnschule-Webseite liegt. Und von dieser Webseite wird nur der Cafeteria Speiseplan ab- und vorgelesen. Nun stellt sich jetzt wie wir dies umsetzen wollen. Bei unseren Recherchen sind wir zunächst auf eine Website gekommen, die erklärt wie Server und Computer interagieren und wie es zustande kommt, dass eine Webseite aufgerufen wird.

https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works

Außerdem haben wir herausgefunden, dass wir ein http request brauchen. Denn der Webserver verarbeitet die Informationen und sendet einen HTTP-Statuscode. Bei erfolgreicher Anforderung sendet der Server ein Datenpaket mit allen für die Seite erforderlichen Informationen an den Webbrowser. Wir versuchen also einen Datenaustausch mithilfe von http zu machen.

Webseiten bestehen im Allgemeinen aus HTML-, CSS- und JavaScript-Dateien, deren Codezeilen detaillierte Informationen darüber enthalten, wie die Webseite dargestellt werden soll. Während HTML-Dokumente die Struktur und Kontrolle einer Webseite definieren, werden die Designinformationen in Cascading Style Sheets (CSS-Dateien) angegeben. Elemente, die die Benutzerinteraktion auf der Webseite unterstützen, werden in der Regel mit JavaScript implementiert. Die Rendering-Engine des Webbrowsers bestimmt, wie der Code interpretiert wird. Je nach verwendetem Webbrowser können Webseiten ein anderes Erscheinungsbild haben. 

https://www.ionos.com/digitalguide/websites/web-development/how-are-websites-accessed/

Wir benötigen aber nicht alle Daten der Stormarnschule-Webseite, sondern nur ein Teil und zwar den Speiseplan. Die Funktion muss also auf die Webseite zugreifen und darf nicht alles vorlesen, sondern nur den Speiseplan für den einen Tag.

***
![image](https://user-images.githubusercontent.com/54152589/68016861-ba73f900-fc95-11e9-9a78-6a2dd681f1b3.png)
***

Als Nächstes haben wir ein Video auf Youtube gefunden, indem ein Programmierer nicht in der NodeJs Console auf der Webseite AWS Lambda arbeitet, sondern sich Node Js heruntergeladen hat. In seinen Videos erklärt er, wie die Laufzeitumgebung NodeJs funktioniert und wie man mit Node JS einen Alexa Skill baut. Zudem erklärt er, dass es auch Node JS Module gibt, die von Programmierern überall auf der Welt programmiert werden. In Node Modules werden Funktionen zusammengefasst und definiert und danach für alle veröffentlicht. 

https://www.youtube.com/watch?v=s-_Fh7CgP_4
https://www.w3schools.com/nodejs/nodejs_modules.asp

***
![image](https://user-images.githubusercontent.com/54152589/68019009-daf28200-fc9a-11e9-8dff-8780cd55229c.png)
***

Diese Videos waren sehr hilfreich, um einen Überblick zu gewinnen. Das haben wir auch einmal ausprobiert. 
Wir haben NodeJs heruntergeladen und installiert. Das Herunterladen von Node JS, ermöglicht das Verwalten von Node Code Bausteinen (Modulen). 

https://www.guru99.com/download-install-node-js.html
https://www.w3schools.com/nodejs/nodejs_modules.asp

Zuvor haben wir gesagt, dass wir nur einen Teil der Daten der Stormarnschul-Webseite benötigen. Man braucht also nur ein Teil der HTML Daten. Wir schreiben jetzt aber eine Funktion in NodeJS. Vielleicht gibt es ja auch ein Node Js Modul, um HTML Text zu ordern bzw. herauszufiltern. 
(das haben wir herausgefunden, als wir ganz simpel node js module html gegooglelt haben und der erste Suchvorschlag von Google war der Parser Modul)

https://www.npmjs.com/package/node-html-parser

Es gibt ein node.js Modul namens HTML parser, welches genau dies tut . Diesen kann man ganz einfach installieren, indem man den Code (siehe unten) in die Kommandozeilenbefehle (cmd) eingibt.

https://www.npmjs.com/package/node-html-parser
https://www.w3schools.com/whatis/whatis_npm.asp

```
npm install --save node-html-parser
```
***
![image](https://user-images.githubusercontent.com/54152589/68400110-c4a36500-0177-11ea-8ba2-73f01b85479c.png) 
***
Um sicher zu gehen, dass Node Js Module in den gewünschten Ordner installiert werden können, muss man in der Eingabeaufforderung /(cmd)/Kommandozeilenbefehle zunächst mit dem cd-(Change Directory)-Befehl zu dem Projektordner des zuvor heruntergeladenen Alexa Skills navigieren. 
In diesem kann man anschließend mit dem Befehl ,npm install—save node-html-parser‘ das Modul zum Editieren von HTML Inhalten zu dem Projekt hinzufügen. Folgend ist die Befehlfolge für unseren Skill aufgezeigt:

```
 cd documents 
 cd code
 npm install--save node-html-parser

```

Zuletzt haben wir also unsere Alexa Lambda Funktion (aus AWS Lambda) auf den Computer heruntergeladen.
Wir wollen aber nicht einen ganz neuen Alexa Skill programmieren, sondern den schon erstellten Alexa Skill mit Slots nutzen. Dafür benötigen wir den Node JS Code des Skills von der AWS Webseite. Wir öffnen AWS Lambda gehen auf Funktionen und suchen uns die serverless-alexa-skill-kit-stormarnspeise-... Funktion aus.
***
![image](https://user-images.githubusercontent.com/54152589/68029138-e489e300-fcb6-11e9-9321-66bcf048bd84.png) 
***
![image](https://user-images.githubusercontent.com/54152589/68029201-08e5bf80-fcb7-11e9-857d-88790cb5498c.png) 
***
Anschließend gehen wir auf Exportfunktion und klicken auf Bereitstellungspaket herunterladen. Der Code wird in Form eines Downloads heruntergeladen. In den Downloads wird dann das serverless-alexa-skill-kit kopiert und in einen neu erstellten Order eingefügt. Das Paket wird anschließend noch gezippt. (ZIP- kompromierter Ordner). Der ZIP-kompromierte Ordner wird später wichtig, wenn der NodeJs Code wieder auf AWS Lambda hochgeladen wird.
Als Nächstes haben wir ein Ordner namens Code, der index.js(Lambda Funktionscode unseres Skills), node module und den node parser html modul beeinhaltet.
=> Jetzt kann in dem Editor Atom der Ordner Code geöffnet werden und wir können am Computer unser Projekt fortführen.

Atom ist ein Open-Source-Texteditor auf Basis von Electron, der von dem Projekt-Hosting-Dienst GitHub für Windows, macOS und Linux entwickelt wird. Electron besteht aus dem Webbrowser Chromium und dem JavaScript-Framework Node.js und erlaubt es, beliebige Anwendungen mit JavaScript, HTML und CSS zu erstellen. 

https://www.google.com/search?q=atom&oq=atom&aqs=chrome..69i57j0l5.1310j0j7&sourceid=chrome&ie=UTF-8

Jetzt können wir unsere Funktion schreiben.
Die erste und zweite Zeile waren schon vorgegeben. Die erste Zeile sagt soviel aus wie, dass Alexa mit eingebunden ist und benötigt wird.
Die zweite Zeile besagt, dass http von unsere Webseite stormarnschule.de benötigt wird und zuletzt wird noch das Node Modul HTML parser mit eingebunden, der die zurückkommenden Daten sortiert, sodass nur der Speiseplan übrig bleibt. 

https://www.twilio.com/blog/2017/08/http-requests-in-node-js.html

```
const Alexa = require("ask-sdk");
const https = require("https");
const HTMLParser = require("node-html-parser");
```
***
![image](https://user-images.githubusercontent.com/54152589/68399878-624a6480-0177-11ea-9af1-2d9b8c26fb62.png) 
***
![image](https://user-images.githubusercontent.com/54152589/68399965-873ed780-0177-11ea-8df5-48d09d548990.png) http reason
***

https://www.youtube.com/watch?v=LoziivfAAjE


Wenn Alexa die Frage : " Was gibt es Mittwoch zu essen" gestellt bekommt, dann springt der Code zum Essen handler.

```
const Essen_Handler =  {
```
Dort gibt der Code an, was er antworten soll. Zunächst prüft der Code nach dem slotvalue.Tag.herdAs (in diesem Fall Mittwoch). Wenn [if (slotValues.Tag.heardAs)] er Mittwoch verstanden hat, wird gewartet (await) bis die Stormarnschul-Webseite wo der Speiseplan ist, erreicht worden ist und die Informationen mithilfe von const html = HTMLParser.parse(speise); strukturiert und herausgefiltert wurde, indem nur der Mittwoch vorgelesen wird. Falls Samstag oder Sonntag erfragt wird oder man Mittwoch falsch geschrieben hat, tritt die else Funktion ein und es wird eine andere Antwort herausgegeben. 
 (else {paragraphs = "an diesem Tag kein Essen in der Cafeteria";})

Nach let/var/const kann jeder beliebige Name stehen. Den Namen definiert man für sich selber. var ist eine Variable und kann sich verändern, während eine const eine Konstante ist, die immer gleich/konstant bleibt. Der Essen Handler enthält alle Information die Alexa benötigt, sobald ein Schlüsselsatz wie z.B "was gibt es Montag zu essen" registriert hat und was darauf geantwortet werden soll. Das Ausführen der Handler Methoden übernimmt AWS Lambda.
Der html.querySelectorAll ("p")[2].structuredText; gibt an in welchem p Text (Html Text) der Inhalt des Speiseplans für den Tag z.B Montag angibt. Das konnten wir nur durch ausprobieren herausfinden. Wir haben zuerst die Zahlen 0 eingesetzt, wonach Alexa mit der Überschrift antwortete. Und erst die 2 gab den Inhalt des Gerichtes/Speiseplans für Montag an. Nach 8 haben wir ein Muster erkannt und haben festgestellt das die Tage/der p Text immer mit einem Unterschied von +3 zwischen einander agiert.
```
 // nur beim Essen_Handler und leseSpeiseplan habe ich Änderungen vorgenommen.
const Essen_Handler =  {
    canHandle(handlerInput) {
        const request = handlerInput.requestEnvelope.request;
        return request.type === 'IntentRequest' && request.intent.name === 'Essen' ;
    },
    // Funktion ist asynchron, da wir mit HTTP hantieren und dies eine asynchrones Protokoll ist
    // Sonst kann await siehe Zeile 185 nicht benutzt werden. Deshalb vor handle das Wort asnyc.
    // Hiermit warnen wir quasi schonmal vor. Mehr wurde an dieser Stelle nicht verändert.
    async handle(handlerInput) {
        const request = handlerInput.requestEnvelope.request;
        const responseBuilder = handlerInput.responseBuilder;
        let sessionAttributes = handlerInput.attributesManager.getSessionAttributes();

        // Definition einer Variable (say), welche den Text enthält, den Alexa spricht.
        let say = 'Hello from Stormarn Cafeteria. Es gibt ';

        let slotStatus = '';
        let resolvedSlot;

        let slotValues = getSlotValues(request.intent.slots);


         // Prüfung ob der angegebene Tag ein gültiger Wert ist bzw. gesetzt ist.
        if (slotValues.Tag.heardAs) {
          // Aufruf der Helfer Methode leseSpeiseplan().
          // Diese ruft die Stormarnschul-Webseite (des Speiseplans) auf und
          // gibt den HTMl Text dieser zurück.
          // await sagt, dass der Code auf eine Antwort der Methode aktiv wartet
          const speiseplanText = await leseSpeiseplan();
          // Html Text wird mit dem node_module HTML_Parser in eine strukturierte Form gebracht.
          const structuredHtml = HTMLParser.parse(speiseplanText);
          // Wir speichern uns den Tag aus dem Eingabetext ab.
          const tag = slotValues.Tag.heardAs;

          // var ausgabe reserviert Speicherplatz für unsere Ausgabe.
          var ausgabe;
          // folgend prüfen wir welcher tag eingegeben wurde
          // wird ein Treffer gefunden, ermitteln wir aus dem Html text, die zu dem Wochentag zugehörige Passage
          // aus dem Speiseplan. Diese speichern wir in unserer Ausgabe ab.
          if(tag == "montag") {
            // in dem strukturierten Html suchen wir zunächst nach allen Texten.
            // in Html wird ein Text immer mit einem p tag umschlossen.
            // [querySelectorAll ist ein Element aus dem Node Html Parser (https://www.npmjs.com/package/node-html-parser)]
            // nun haben wir eine Liste aller Textelemte der Speiseplan Seite
            // Die Zahl hinter der Methode beschreibt welches Textelement ausgegeben werden soll.
            // Die richtigen Zahlen haben wir durch Ausprobieren gefunden
            // 'structuredText' am Ende wandelt unsere Auswahl in menschlich lesbaren Text zurück um.
          ausgabe = structuredHtml.querySelectorAll("p")[2].structuredText;
          }
          else if (tag == "dienstag"){
          ausgabe = structuredHtml.querySelectorAll("p")[5].structuredText;
          }
          else if (tag == "mittwoch"){
          ausgabe = structuredHtml.querySelectorAll("p")[8].structuredText;
          }
          else if (tag == "donnerstag"){
          ausgabe = structuredHtml.querySelectorAll("p")[11].structuredText;
          }
          else if (tag == "freitag"){
          ausgabe = structuredHtml.querySelectorAll("p")[14].structuredText;
          }
          else {
            // Ausgabe falls kein gültiger Wochentag genannt wurde
            ausgabe = "an diesem Tag kein Essen in der Cafeteria";
          }

          // Ausgabe wird in der Console ausgegeben, um im Fehlerfall analysieren zu können
          console.log(ausgabe);
          // Ausgabe wird an den Alexa Sprech-Text (gespeichert in say) angehangen
          say += ausgabe;

        // Fehlerbehandlung falls falsche Eingaben kommen
        // Wurde von Alexa Lambda erzeugt. Wir haben hier nur Texte angepasst.
        } else {
            slotStatus += 'Der angegebene Tag war ungültig. ';
        }


        if( (slotValues.Tag.ERstatus === 'ER_SUCCESS_NO_MATCH') ||  (!slotValues.Tag.heardAs) ) {
            slotStatus += 'A few valid values are, ' + sayArray(getExampleSlotValues('Essen','Tag'), 'or');
        }

        say += slotStatus;

        // say beinhaltet den Text für unsere Ausgabe. Diese soll von Alexa gesprochen werden.
        // Alexa spricht den Text nur dann, wenn wir unsere say-Variable in den speak-baustein mit einbinden.
        // Der unten dafür dargestellte Code war schon in der AWS Funktion mit beeinhltet.
        return responseBuilder
            .speak(say)
            .reprompt('try again, ' + say)
            .getResponse();
    },
};
```
Als Nächstes muss aber auch noch die leseSpeiseplan abgelesen werden.
Die Funktion für den Speiseplan ist asynchron, da das http Protokoll von der Stormarnschul webseite auch asynchron ist. Asynchron bedeuted, dass der Server nicht Bescheid sagt, wenn das http Protokoll angekommen ist. Deshalb muss auch auf die Funktion leseSpeiseplan gewartet werden. (await leseSpeiseplan)
Die Funktion leseSpeisepln gibt ein Versprechen, den Webseiteninhalt zu holen.
(erster eintrag von google wennn man nach alexa http request sucht unter step 2) 

https://docs.aws.amazon.com/de_de/lambda/latest/dg/nodejs-prog-model-handler.html
https://developer.amazon.com/de/blogs/alexa/post/a9ef18b2-ef68-44d4-86eb-dbdb293853bb/alexa-skill-recipe-making-http-requests-to-get-data-from-an-external-api

***
![image](https://user-images.githubusercontent.com/54152589/68405387-4b5c4000-0180-11ea-9d3c-5fe87285697a.png)
***

```

// Hilfsfunktion für das Abrufen der Stormarnschule-Speiseplan-Webseite
// Async da es sich bei HTTP um ein asynchrones Protokoll handelt.
// Die Funktion basiert auf den Anleitungen zum schrieben einer HTTP Request Funktion zweier Webseiten:
// https://docs.aws.amazon.com/de_de/lambda/latest/dg/nodejs-prog-model-handler.html
// https://developer.amazon.com/de/blogs/alexa/post/a9ef18b2-ef68-44d4-86eb-dbdb293853bb/alexa-skill-recipe-making-http-requests-to-get-data-from-an-external-api
async function leseSpeiseplan(){
    // Da Http nicht direkt eine Antwort gibt, kann unsere Methode nur ein
    //'Verprechen' zurückgeben, dass es die Daten weitergibt, sobald sie da sind.
    return new Promise((resolve, reject) => {
    // https ist ein Node Modul, welches ganz oben eingebunden ist (bereits von Alexa Lambda gemacht)
    // Mit https setzen wir einen GET Request auf die URL der Stormarnschule ab.
    // res steht für Response und enthält die Antwort, sobald diese eintrifft.
    https.get("https://www.stormarnschule.de/aktuelles/speiseplan", (res) => {
      // Prüfung auf HTTP Status code. 200 steht für ok. Kommt etwas anderes soll ein Fehler ausgegeben werden.
      if (res.statusCode.toString() !== '200') {
        // Falls der Status Code nicht 200 ist, wird für die Fehleranalyse im Log der Status Code angezeigt.
        // Ohne diese Zeile könnte man Fehler nicht im Amazon Lambda Cloudwatch Log sehen.
        // ${} wird gebraucht um den status code zusammen mit dem Text auszugeben
        // (https://stackoverflow.com/questions/35835362/what-does-dollar-sign-and-curly-braces-mean-in-a-string-in-javascript)
        reject(new Error(`http status ${res.statusCode.toString()}`));
      }
      // Übernommen aus Alexa Webseiten, siehe Kommentar an Funktionskopf (leseSpeiseplan())
      res.setEncoding("utf8");
      let body = "";
      // wenn Daten ankommen, kommen diese eventuell in mehreren Paketen?
      // Im Folgenden werden die Daten aneinandergehängt.
      res.on("data", (chunk) => { body += chunk; });
      // Wird das Ende der Daten erreicht soll versucht werden die Daten an den Aufrufer dieser Funktion weiterzugeben,
      // im Fehlerfall wird wieder eine Nachricht in die Console AMAZON Cloudwatch gestellt.
      // Rest aus Internetquellen übernommen.
      res.on("end", () => {
        try {
          resolve(body);
        } catch (e) {
          console.error(e.message);
          reject(e);
        }
      });
    }).end();
      });
}
    


```
Quellen:
https://entwickler.de/online/javascript-ueberall-webserverprogrammierung-mit-node-js-159630.html
https://www.ionos.de/digitalguide/websites/web-entwicklung/einfuehrung-in-nodejs/
https://www.w3schools.com/nodejs/nodejs_modules.asp

Videos zum Lernen von NodeJS: 
https://www.youtube.com/watch?v=U57kU311-nE ; https://www.youtube.com/watch?v=BBOUfdUZIVo

Diese Funktion haben wir dann gespeichert. Als Nächstes wollten wir ausprobieren, ob unsere neu bearbeitete Funktion funktioniert. Wir haben unsere Funktion also wieder einmal in einen Zip-komprimierten Ordner umgewandelt, damit dieser auf AWS hochgeladen werden kann. Wenn dieser hochgeladen wurde und die Funktion in AWS gespeichert wurde, kann der Skill in der Amazon Developer Console getestet werden.


## Herausforderungen

1. HelpIntent

Der HelpIntent hat ab und zu funktioniert, aber ist im Endeffekt nicht sehr zuverlässig. 

2. Alexa mag keine Sonderzeichen

Unsere neu erstellte Funktion (leseSpeiseplan), die den Stundenplan von der Stormarnschule Webseite abliest funktioniert nicht, wenn ein nicht bekanntes Zeichen wie ein & auf dem Speiseplan steht. Da Alexa das Sonderzeichen nicht kennt, wird dann der Vorgang abgebrochen.
***
![image](https://user-images.githubusercontent.com/54152589/68030426-bce84a00-fcb9-11e9-950c-620b1ffa28bf.png)
***

3. Der Umweg des Herunterladen des NodeJS auf den Computer

Die Funktion (leseSpeiseplan) funktionierte nur mit dem HTML Parser Modul von NodeJS, weshalb wir daher NodeJS heruntergeladen haben und dazu den HTML Parser Modul. Wir wussten nicht ob man auch ein Node JS Modul in AWS LAmbda hinzufügen konnten. Im Internet sind wir nur auf die Weise gestoßen Node JS herunterzuladen.

4. Fehlermeldungen

Natürlich hat unsere Funktion nicht beim ersten Mal schon funktioniert. Nach vielen Versuchen und Anläufen hat er uns endlich keine Fehlermeldung mehr gezeigt. Zum Ende hin haben wir herausgefunden, wo wir die Gründe der Fehlermeldung auf AWS Lambda nachschauen können. Neben der Konfiguration kann man Überwachung auswählen und die Protokolle in der Cloud Watch anzeigen lassen, wodurch man alle Fehlermeldungen sehen kann. Außerdem kann man sehen, warum der Test fehlgeschlagen ist.

# Ergebnis
***
![image](https://user-images.githubusercontent.com/54152589/68023559-c8cb1080-fca7-11e9-9418-21628e3a968d.png)
***
![image](https://user-images.githubusercontent.com/54152589/68023590-dda7a400-fca7-11e9-9c5b-4c2c3355cb2b.png)
***
Der Alexa Cafeteria Speiseplan mit dem Invocation Name stormarn speise ist ein fertiger Alexa Skill. Mithilfe der Spracherkennungssoftware von Amazon kann man Alexa nach dem Speiseplan der Cafeteria von Montag bis Sonntag fragen.

Der Alexa Kalender Skill mit dem Invocation Name schul kalender ist nun auch fertig. Wir können nun fragen, wann unsere Ferien sind oder wann wir Vorabi schreiben.


