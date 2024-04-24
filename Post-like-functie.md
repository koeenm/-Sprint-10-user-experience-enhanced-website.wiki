Shoutout naar Ryan, ik heb de code van hem overgenomen, eerst had ik al de like functie voor elkaar gekregen, maar sloeg het niet op in de server. Dankzij de code van Ryan werkt dat nu wel. Dus ga ik de code uitwerken zodat ik het ook goed begrijp

## Server.js

Als eerste maak je een post route aan en schrijf je consts voor het id van het initiatief en voor de likes.

``` js
app.post("/like", async function (request, response) {
  const initiatiefId = request.body.initiatiefId;
  const likes = request.body.likes;
```

Hierna schrijf je een if statement voor de 'intiatiefID' const en fetch je data uit directus: (elaborate)

``` js
      fetchJson(`${apiUrl}/${initiatiefId}`, {
          method: "PATCH",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({ likes: likes })
```

Dit zorgt ervoor dat de aantal like in directus update.

Hierna schrijf je een else waarin je een response me geeft in het geval de service niet gevonden word:

``` js
  } else {
    // Laat het weten als de service niet gevonden is.
    console.log("Service niet gevonden voor ID:", initiatiefId);
    response.status(404).send("Service niet gevonden");
  }
});
```

## Script.js

Het script is twee keer zo lang dan de server.js, in de comments van mijn [script.js](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/blob/main/public/script.js) staat uitgelegd hoe de code werkt:  

## ejs

Om de like te kunnen posten maak je eerst een form aan waarbij je een "post" method meegeeft

Hierna voeg je een label met een input toe, hier doe ik daarna nog een span bij waarbij de hoeveelheid likes word meegegeven. Dit zorgt er ook voor dat je, wanneer je de site refresht de like count ziet toenemen omdat dit uit de server word opgehaald

``` html
 <form action="/like" method="POST">
    <label class="heart-checkbox" for="<%= aanbod.id %>-like">
       <input type="checkbox" name="like" id="<%= aanbod.id %>-like" value="<%= aanbod.id %>" />
       <span><%= aanbod.likes %></span>
    </label>
  </form>            
```

